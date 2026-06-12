# Research: sources/cmake/Tests/RunCMake/VsNugetPackageRestore/VsNugetPackageRestore.cmake

## Purpose
Scenario definition for the consumer side of the NuGet restore test. It declares a small C# executable that references a NuGet package and writes a `nuget.config` file into the build tree.

## Important APIs/Data Structures
Uses `enable_language(CSharp)`, `add_executable`, `configure_file`, and target properties `VS_DOTNET_TARGET_FRAMEWORK_VERSION`, `VS_DOTNET_REFERENCES`, and `VS_PACKAGE_REFERENCES`.

## Control Flow
After enabling C#, the script creates `TestProgram`, configures `nuget.config` from the template, and stamps the target with the package reference `NuGetTestProject_1.0.0` that Visual Studio should restore.

## Dependencies
Depends on `Program.cs`, `nuget.config.in`, a reachable package feed matching the config file, and Visual Studio-style C# project generation.

## Integration Points
Configured by `RunCMakeTest.cmake`; the generated project is then built repeatedly with different restore modes.

## Risks
Any mismatch between package naming, feed configuration, or VS property translation will surface as restore failures rather than compile failures.

## Test/Build Signals
Successful generation should leave a consumer project plus `nuget.config`; later build results indicate whether package restoration was disabled, enabled, or mis-specified.
