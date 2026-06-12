# Research: sources/gcc/c++tools/resolver.cc

## Purpose
`sources/gcc/c++tools/resolver.cc` implements the file-backed module-resolution portion of GCC's experimental C++ modules mapper server. It stores mappings from module or include names to compiled module interface (CMI) paths, loads tuple files describing those mappings, answers protocol requests from `libcody`, and optionally performs default translation by deriving expected `.gcm` filenames and checking whether they exist.

## Important APIs/Data Structures
- The central class is `module_resolver`, defined in `resolver.h` and implemented here.
- Important state members inferred from usage:
  - `repo`: repository/root directory used for relative lookups
  - `map`: mapping from module/include names to resolved CMI paths
  - `ident`: expected client identity string for connect validation
  - `fd_repo`: cached directory descriptor for repository-relative `fstatat` lookups
  - `default_map` and `default_translate`: policy booleans set by the constructor
- Important methods:
  - lifecycle/configuration: constructor, destructor, `set_repo`, `add_mapping`
  - file ingestion: `read_tuple_file`
  - protocol handlers: `ConnectRequest`, `ModuleRepoRequest`, `ModuleExportRequest`, `ModuleImportRequest`, `IncludeTranslateRequest`, `ModuleCompiledRequest`
  - helper behavior: `cmi_response`, `GetCMISuffix`
- Platform-feature macros from `config.h` drive implementation choices: `MAPPED_READING`, `HOST_HAS_O_CLOEXEC`, `HAVE_SYS_MMAN_H`, and `HAVE_FSTATAT`.

## Control Flow
Construction stores the default mapping and translation policies; destruction closes the cached repository descriptor if one was opened. Mapping setup is incremental: `set_repo` updates the repository path, while `add_mapping` inserts or overwrites a single module-to-file association depending on the `force` flag.

`read_tuple_file` is the main ingestion path. It `fstat`s the file, maps or reads it whole into memory, then scans line by line. Each non-empty line is tokenized into a key and optional path, with optional prefix filtering for files that multiplex different record types. Records beginning with `$` are metadata directives; `$root` updates the repository, while unknown directives are treated as a line-number error. Ordinary records add or update `map`, defaulting missing filenames through `GetCMIName(module)`.

Protocol handling is thin and stateful:
- `ConnectRequest` validates protocol version, tool name (`GCC` only), and optional client identity, then sends either an error or a positive connection response.
- `ModuleRepoRequest` returns the configured repository path.
- `ModuleExportRequest` and `ModuleImportRequest` share `cmi_response`, which looks up a module, optionally synthesizes a default filename when `default_map` is enabled, caches that result, and returns either a pathname or an error.
- `IncludeTranslateRequest` performs include-name translation. If no cached mapping exists and `default_translate` is enabled, it derives a candidate filename, checks whether the file exists in `repo` or the current directory, caches success or failure, and returns either a pathname or `false`.
- `ModuleCompiledRequest` currently accepts notifications unconditionally and replies with `OK`, making it a stub acknowledgment path rather than a state-mutating transaction.

## Dependencies
- Depends on `config.h` for platform capability macros.
- Depends on `resolver.h` for the class declaration and on `libcody` protocol types through `Cody::Server`, `Cody::Flags`, and `Cody::Version`.
- Uses POSIX filesystem and I/O facilities: `open`, `close`, `read`, `fstat`, `stat`, optional `mmap`, and optional `fstatat`.
- Uses standard C++ library facilities such as `std::string`, `std::unique_ptr`, and `std::find`.

## Integration Points
- Integrated into the `g++-mapper-server` binary built in this directory.
- Consumes configuration emitted by `configure`/`config.h`, which changes how files are read and how repository lookups are performed.
- Serves GCC's modules mapping protocol by answering connection, repo, import/export, include translation, and compilation-notification requests from clients.
- Works with tuple-file inputs that define `$root` and module mappings, allowing external mapping files to seed the resolver state.

## Risks
- `read_tuple_file` ignores a final unterminated line, which is deliberate in the code but can silently drop the last mapping in malformed files.
- The parser uses a `goto`-based prefix-search loop and minimal validation. Unexpected tuple-file formats can yield partial ingestion or integer line-number error returns that callers must interpret correctly.
- `IncludeTranslateRequest` caches negative lookups by storing empty strings. That improves repeated performance but can make later filesystem changes invisible unless the resolver is recreated or the map is overwritten.
- `ModuleCompiledRequest` does not update the map or persist any state, so clients expecting the server to learn newly built modules from that notification alone will not get that behavior.
- The repository descriptor cache can settle into `-2` on open failure, making subsequent requests consistently fail fast for repo-relative lookups until process restart.

## Test/Build Signals
- Build-time signals come from the need to compile both mmap and non-mmap paths, plus optional `fstatat` and `O_CLOEXEC` branches based on `config.h`.
- Correct runtime signals include successful `ConnectResponse("gcc")`, `PathnameResponse` for known modules, `BoolResponse(false)` for unresolved include translations, and `OKResponse()` for compilation notifications.
- Tuple-file ingestion success is signaled by a zero return from `read_tuple_file`; negative values report system-call failures via `-errno`, while positive values identify the first malformed line.
- Integration success for this file is reflected in whether the mapper server can answer import/export and include-translation requests with stable paths under the configured repository.
