# Research: sources/binutils-gdb/gdb/python/python-limited-api-missing.h

Source group: `group-000344-00eb9e4a7ed3`
Grouped report: `Docs/researches/groups/group-000344-00eb9e4a7ed3_research.md`

## `sources/binutils-gdb/gdb/python/python-limited-api-missing.h`
- Purpose: declares Python C-API symbols that GDB needs but that are missing from the Python limited API, gated under `#ifdef Py_LIMITED_API`.
- Important symbols: forward declaration of `PyInitConfig` and PEP-741 configuration functions (`PyInitConfig_Create/Free/SetInt/SetStr/GetError/GetExitCode`, `Py_InitializeFromInitConfig`), `PyOS_ReadlineFunctionPointer`, and `PyRun_InteractiveLoop`.
- Configuration/behavior: only active when building against the limited API; wrapped in `extern "C"` for C++ linkage correctness.
- Dependencies: depends on `Python.h` having already been included; this file is pulled from `python-internal.h`.
- Integration role: fills declaration gaps so the rest of GDB’s Python initialization/readline code can compile against limited-API builds without scattering ad hoc declarations.
- Risks/study notes: purely declarative, so ABI correctness depends on these prototypes matching the actual Python runtime; because this is a workaround header, version drift in the limited API is the main maintenance concern visible from this file.
