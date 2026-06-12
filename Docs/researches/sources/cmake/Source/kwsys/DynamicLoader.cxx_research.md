# Research: sources/cmake/Source/kwsys/DynamicLoader.cxx

## Purpose
`DynamicLoader.cxx` implements KWSys’s cross-platform dynamic library loading abstraction. It hides platform-specific APIs for opening shared libraries, looking up symbols, closing handles, and retrieving loader error messages.

## Important APIs/Data Structures
- `DynamicLoader::OpenLibrary(libname)` and `OpenLibrary(libname, flags)`: open a shared library with optional behavior flags.
- `DynamicLoader::CloseLibrary`: release a loaded module handle.
- `DynamicLoader::GetSymbolAddress`: resolve a symbol to a function-pointer-compatible type.
- `DynamicLoader::LastError`: expose the platform loader’s last diagnostic.
- `CHECK_OPEN_FLAGS` macro: validates requested flags against the subset supported by each platform branch.
- Platform-specific handle/symbol conventions vary across:
- no-shared-library stubs;
- HP-UX `shl_load`;
- legacy macOS `NSLinkModule`;
- Win32 `LoadLibraryExW`/`GetProcAddress`;
- BeOS/Haiku `load_add_on`;
- FreeMiNT `dld_*`;
- POSIX `dlopen`/`dlsym`.

## Control Flow
- A simple overload forwards `OpenLibrary(libname)` to the flagged overload with `0`.
- Preprocessor selection chooses one complete implementation block for the target platform.
- Each implementation:
- validates flags with `CHECK_OPEN_FLAGS`;
- opens the library using the platform API;
- returns a platform-specific handle type or null on failure;
- resolves symbols by translating the returned data pointer into the API’s function-pointer typedef;
- closes the handle with the matching unload primitive;
- reports loader diagnostics through `LastError`.
- On Windows, path conversion uses `Encoding::ToWindowsExtendedPath` so long paths and Unicode file names work with `LoadLibraryExW`.

## Dependencies
- Generated KWSys headers plus `Encoding.hxx`.
- Strong platform API dependencies: `windows.h`, `dlfcn.h`, `dl.h`, Mach-O dyld headers, BeOS, or FreeMiNT loader headers depending on target.

## Integration Points
- Used wherever KWSys or CMake need runtime plugin/module loading without hardcoding one OS loader interface.
- Interacts with KWSys encoding utilities on Windows to bridge UTF-8-ish narrow strings to wide Win32 APIs.
- Flag support such as `SearchBesideLibrary` and `RTLDGlobal` exposes a controlled subset of loader tuning to callers.

## Risks
- Function-pointer casting from `void*` is inherently nonportable in strict C++ terms; the implementation uses unions or reinterpretation as a pragmatic systems-level compromise.
- Each platform branch can drift independently, and some rare targets are hard to exercise in normal CI.
- `LastError` semantics vary by platform; some branches return generic or transient diagnostics rather than rich structured errors.
- Unsupported flags fail immediately, so adding new caller expectations requires touching multiple branches.

## Test/Build Signals
- Build coverage across supported platforms is crucial because the file is mostly preprocessor-selected implementations.
- Runtime tests should cover successful load/symbol lookup/close and expected failures for missing libraries or symbols.
- KWSys includes dynamic-loader tests elsewhere in the tree, which are the natural signal for this abstraction’s correctness.
