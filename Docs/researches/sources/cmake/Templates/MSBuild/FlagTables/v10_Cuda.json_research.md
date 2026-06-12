# Research: sources/cmake/Templates/MSBuild/FlagTables/v10_Cuda.json

## Purpose
This file defines the Visual Studio 2010 (`v10`) MSBuild flag table for CUDA compiler options. It captures a small, targeted set of NVCC-related switches for CMake’s MSBuild integration.

## Important APIs/data structures
- The top-level array contains 18 entries spanning 7 property names.
- Each entry uses `name`, `switch`, `comment`, `value`, and `flags`.
- Core property families are `AdditionalCompilerOptions`, `CudaRuntime`, `FastMath`, `GPUDebugInfo`, `HostDebugInfo`, `Keep`, and `MaxRegCount`.
- `flags` are limited to `UserValue`, `UserFollowing`, and `SpaceAppendable`, reflecting NVCC syntaxes that accept either attached or following arguments.

## Control flow
- The file is declarative only.
- Consumers match NVCC-oriented switches such as `cudart=static`, `use_fast_math`, `-device-debug`, or `maxrregcount=` and convert them to normalized tool properties.
- Multiple spellings for host compiler forwarding are encoded explicitly, which lets the consuming parser accept both attached and separated forms.

## Dependencies
- The table depends on the same MSBuild flag-table reader used for other tools.
- Its semantics assume CUDA support is represented as a dedicated MSBuild tool with NVCC-compatible switch grammar.

## Integration points
- It integrates where CMake must understand or emit CUDA compile settings inside Visual Studio project files.
- The presence of host-debug and host-compiler forwarding properties suggests coordination with a separate host-compiler table rather than full standalone coverage.

## Risks
- Coverage is intentionally narrow; unsupported CUDA switches would have to flow through generic additional-options handling or be lost.
- Dual spellings such as `Xcompiler=` versus `Xcompiler` create parser sensitivity around how payloads are captured.
- The file is `v10`-scoped and may not reflect later CUDA/MSBuild tooling changes.

## Test/build signals
- No tests are embedded in the file.
- Build-system regressions would likely appear as missing CUDA runtime mode selection, dropped host options, or incorrect debug behavior in generated Visual Studio CUDA projects.
