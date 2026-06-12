# Research: sources/cmake/Tests/RunCMake/VsDotnetSdk/VsDotnetSdkXamlFiles.cmake

## Purpose
Defines the WPF-flavored C# target used by the `VsDotnetSdk` RunCMake test and exercises CMake source metadata that should map XAML, code-behind, and `.resx` inputs into the generated Visual Studio SDK-style project file.

## Important APIs/Data Structures
Uses `enable_language(CSharp)`, `include(CSharpUtilities)`, `add_executable`, `target_sources`, `csharp_set_xaml_cs_properties`, `csharp_set_designer_cs_properties`, `set_target_properties`, and `set_property` on both sources and the target. Key data is the `dotNetSdkWpfApp` target plus the `DOTNET_SDK`, `DOTNET_TARGET_FRAMEWORK`, `VS_XAML_TYPE`, and `VS_DOTNET_REFERENCES` properties.

## Control Flow
The file returns immediately if no C# compiler is configured. Otherwise it declares the executable, attaches the XAML and resource companion files, annotates code-behind relationships, sets the SDK and target framework, marks `App.xaml` as an `ApplicationDefinition`, and finally lists the .NET assembly references that the generated project should import.

## Dependencies
Depends on the CSharp language frontend, the `CSharpUtilities` module, and the companion source files in the same directory: `App.xaml`, `App.xaml.cs`, `MainWindow.xaml`, `MainWindow.xaml.cs`, `Resources.Designer.cs`, and `Resources.resx`.

## Integration Points
Consumed by the generic `VsDotnetSdk/CMakeLists.txt` harness and validated by `VsDotnetSdkXamlFiles-check.cmake`, which inspects the emitted `.csproj` for the expected application/page/resource items.

## Risks
The test is tightly coupled to Visual Studio SDK-style project XML shape. Changes in project item ordering, metadata naming, or WPF support in CMake/VS could break the follow-up checker even if the build remains functionally correct.

## Test/Build Signals
A successful configure step emits a `dotNetSdkWpfApp.csproj`; later checks expect XAML links for `App.xaml` and `MainWindow.xaml` plus an embedded `Resources.resx` entry.
