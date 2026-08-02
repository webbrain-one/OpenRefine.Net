

# OpenRefine.Net
 
Una implementación de cliente en .NET para la API de OpenRefine. Compilado y probado con OpenRefine v3.4.1.

Características compatibles:

- Crear proyecto
- Obtener modelos de proyecto
- Aplicar operaciones
- Exportar filas
- Eliminar proyecto
- Obtener metadatos de todos los proyectos
- Verificar estado de procesos asíncronos

## Configuración
De forma predeterminada, la URL del servidor de OpenRefine es http://127.0.0.1:3333 o puede proporcionar un HttpClient en el constructor.

```csharp
var _client = new OpenRefineClient(); // new OpenRefineClient("YOUR_OPENREFINE_URL"); or new OpenRefineClient(_customHttpClient);

var fileInfo = new FileInfo("Samples/dates.txt");

var content = new byte[fileInfo.Length];

using var fs = fileInfo.OpenRead();
await fs.ReadAsync(content);

var project = await _client.CreateProjectAsync(new CreateProjectRequest
{
    ProjectName = fileInfo.Name,
    FileName = fileInfo.Name,
    Content = content
});

var operations = File.ReadAllText("Samples/operations.json");

var appliedOps = await _client.ApplyOperationsAsync(new ApplyOperationsRequest
{
    ProjectId = project.ProjectId,
    Operations = operations
});

var fileName = await _client.ExportRowsAsync(new ExportRowsRequest { 
    ProjectId = project.ProjectId,
    FileName = "test.csv"
});

var results = File.ReadAllText(fileName);

var deleted = await _client.DeleteProjectAsync(new DeleteProjectRequest {
    ProjectId = project.ProjectId
});

Console.WriteLine(results);
```

## Instalación

Clona este repositorio o usa el paquete [NuGet](https://www.nuget.org/packages/OpenRefine.Net/).

## Pruebas

Debe tener OpenRefine en ejecución en http://localhost:3333.

```sh
> dotnet test
```

## Contribuir

¡Las solicitudes de extracción (pull requests) con pruebas exitosas son bienvenidas!
