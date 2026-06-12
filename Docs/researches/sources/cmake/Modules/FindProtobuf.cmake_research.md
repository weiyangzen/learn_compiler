# Research: sources/cmake/Modules/FindProtobuf.cmake

## Purpose
`FindProtobuf.cmake` is the module-mode finder for Google's Protocol Buffers. It discovers the core libraries, `protoc` compiler, include directory, derives the library version, exports imported targets, and provides source-generation commands for `.proto` files.

## Important APIs/data structures
- Public entrypoint: `find_package(Protobuf [<version>])` in module mode.
- Result variables: `Protobuf_FOUND`, `Protobuf_VERSION`, `Protobuf_INCLUDE_DIRS`, `Protobuf_LIBRARIES`, `Protobuf_PROTOC_LIBRARIES`, `Protobuf_LITE_LIBRARIES`.
- Cache/input variables: `Protobuf_INCLUDE_DIR`, `Protobuf_LIBRARY`, `Protobuf_PROTOC_LIBRARY`, `Protobuf_PROTOC_EXECUTABLE`, debug variants, `Protobuf_SRC_ROOT_FOLDER`, `Protobuf_USE_STATIC_LIBS`, `Protobuf_DEBUG`.
- Imported targets:
  - `protobuf::libprotobuf`
  - `protobuf::libprotobuf-lite`
  - `protobuf::libprotoc`
  - `protobuf::protoc`
- Public commands:
  - `protobuf_generate(...)`
  - deprecated `protobuf_generate_cpp(...)`
  - deprecated `protobuf_generate_python(...)`
- Core helper: `_protobuf_find_libraries(name filename)`.

## Control flow
The file defines generation commands first. `protobuf_generate()` parses target/output/language/plugin/import arguments, derives default extensions by language, gathers `.proto` sources either from explicit arguments or a target's source list, computes include paths, and emits `add_custom_command()` rules invoking `protoc`. Deprecated wrapper commands translate their arguments into `protobuf_generate()`.

Discovery logic then normalizes legacy `PROTOBUF_*` inputs into `Protobuf_*`, adjusts `CMAKE_FIND_LIBRARY_SUFFIXES` when static libraries are preferred, and uses `_protobuf_find_libraries()` to resolve release/debug variants for the main protobuf library, lite library, and protoc library. On MSVC it also probes `Protobuf_SRC_ROOT_FOLDER` and temporarily changes `CMAKE_FIND_LIBRARY_PREFIXES` to include `lib`.

The module finds `google/protobuf/service.h`, finds `protoc`, and parses `google/protobuf/stubs/common.h` to compute `Protobuf_VERSION` from `GOOGLE_PROTOBUF_VERSION`. If `protoc` is present, it executes `protoc --version` and warns when the compiler version doesn't match the library version, with compatibility logic for newer protoc version strings.

On success it constructs imported library/executable targets with configuration-specific locations, include directories, `cxx_std_11` compile features for sufficiently new versions, `PROTOBUF_USE_DLLS` definitions for Windows shared builds, and `Threads::Threads` linkage on UNIX when available. `find_package_handle_standard_args()` validates the main library and include dir, then compatibility uppercase variables are backfilled.

## Dependencies
- `SelectLibraryConfigurations.cmake`.
- `FindThreads.cmake` on UNIX.
- `FindPackageHandleStandardArgs.cmake`.
- External `protoc` executable for generation and version checks.

## Integration points
- Consumers can directly link `protobuf::libprotobuf` or related imported targets.
- Build rules can call `protobuf_generate()` to add generated sources to targets.
- The module interoperates with both new `Protobuf_*` and legacy `PROTOBUF_*` variable names.
- It explicitly distinguishes module mode from config mode and expects callers to prefer config mode when upstream CMake packages are installed.

## Risks
- The module mixes package discovery with substantial code-generation command logic, so behavior spans both configure-time and build-time concerns.
- Generation commands assume `protobuf::protoc` or `Protobuf_PROTOC_EXECUTABLE` is available; missing compiler support produces explicit errors.
- Version parsing depends on `common.h` macro layout and protoc output format.
- Static/shared preference mutates global find-library suffix behavior temporarily.
- The deprecated wrappers work only reliably within the same directory scope as the `find_package(Protobuf)` call.

## Test/build signals
- Successful resolution of the main protobuf library and include directory is the package-found signal.
- `common.h` parsing provides the version signal used by FPHSA.
- `protoc --version` provides a consistency check between compiler and libraries.
- `add_custom_command()` generation rules, imported targets, compile features, and thread linkage are the main build integration signals once discovery succeeds.
