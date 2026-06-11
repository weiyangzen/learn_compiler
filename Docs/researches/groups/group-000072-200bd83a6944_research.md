## `sources/bcc/src/cc/bcc_syms.cc`
- Purpose: implements BCC symbol resolution for kernel symbols (`KSyms`), per-process modules (`ProcSyms`), and build-id based lookup (`BuildSyms`), then exposes them through the C ABI in `extern "C"`.
- Important symbols/configuration: `ProcStat` tracks `/proc/<pid>/exe`, root, and mount namespace staleness; `ProcSyms::ModulePath` optionally resolves paths through a target process root namespace with `openat`; `ProcSyms::Module` classifies modules as `EXEC`, `SO`, `PERF_MAP`, `VDSO`, or `UNKNOWN`; default `bcc_symbol_option` enables debug-file use, CRC checking, lazy symbolization, and function/ifunc filtering.
- Dependencies/integration: relies on `bcc_procutils_each_module`, `bcc_procutils_each_ksym`, ELF helpers (`bcc_elf_*`), perf-map helpers, `abi::__cxa_demangle`, and `bcc_symbol` ABI from the header. `resolve_addr` uses module range data from `/proc/<pid>/maps`, and shared objects require `.text` metadata plus `__so_calc_mod_offset`.
- Risks: `readlink()` results in `ProcStat::refresh_root()` are not explicitly NUL-terminated before comparison/assignment, which is a correctness hazard; ownership is mixed (`sym->module` may be borrowed or heap-allocated depending on API path, `demangle_name` may need freeing); many failures degrade silently to partial symbol info; address lookup in nested symbols is subtle and easy to regress.
- Study notes: `find_addr()`’s backward walk is the key algorithm for nested symbol ranges; `resolve_addr()` prefers actual module ranges, then falls back to perf maps when ELF symbol lookup fails; `bcc_resolve_symname()` converts virtual/load addresses to file offsets for `ET_EXEC`/`ET_DYN`.

## `sources/bcc/src/cc/bcc_syms.h`
- Purpose: public C header for symbol-cache, build-id symbol-cache, and address conversion APIs.
- Important symbols/configuration: `struct bcc_symbol`, `struct bcc_symbol_option`, `BCC_SYM_ALL_TYPES`, `STT_GNU_IFUNC`, and PPC64-specific `STT_PPC64_ELFV2_SYM_LEP`.
- Dependencies/integration: includes `linux/bpf.h` for `bpf_stack_build_id` and `bcc_proc.h` for `mod_info`; defines the ABI consumed by C, C++, and language bindings.
- Risks: ownership rules are partly comment-based rather than type-enforced, especially for `demangle_name` and `sym->module`; symbol-type bitmask semantics depend on ELF constants and platform-specific symbol handling.
- Study notes: the header separates normal runtime symbolization from build-id stackmap support, and exposes the `.so` address translation helpers used by higher layers.

## `sources/bcc/src/cc/bcc_usdt.h`
- Purpose: C ABI for USDT probe discovery, enabling, semaphore handling, argument decoding, and uprobe enumeration.
- Important symbols/configuration: opaque constructors `bcc_usdt_new_frompid` / `bcc_usdt_new_frompath`; metadata structs `bcc_usdt`, `bcc_usdt_location`, and `bcc_usdt_argument`; argument validity bitmask flags like `BCC_USDT_ARGUMENT_DEREF_OFFSET` and `BCC_USDT_ARGUMENT_BASE_REGISTER_NAME`.
- Dependencies/integration: this is declaration-only here; it defines the interface expected by the rest of BCC and language bindings for USDT probe activation and argument code generation (`bcc_usdt_genargs`, arg CType queries).
- Risks: ownership/lifetime of returned strings and opaque handles is not described in this file; the fully-specified probe APIs indicate multiple matching modes that callers must use consistently.
- Study notes: `BCC_USDT_HAS_FULLY_SPECIFIED_PROBE` is a capability macro for bindings; the API distinguishes probe metadata enumeration from probe enablement and semaphore adjustment.

## `sources/bcc/src/cc/bcc_version.h.in`
- Purpose: CMake/configure template for generated library version macros.
- Important symbols/configuration: `LIBBCC_VERSION`, major/minor/patch macros, packed integer `LIBBCC_VERSION_CODE`, and `LIBBCC_VERSION_GEQ(a,b,c)`.
- Dependencies/integration: consumed at build time when `@REVISION@` placeholders are substituted; supports compile-time feature gating in downstream code.
- Risks: patch version is clamped to 255 in the packed encoding, so very large patch numbers lose precision in `LIBBCC_VERSION_CODE`.
- Study notes: this is purely build metadata; it matters for ABI/feature checks rather than runtime logic.

## `sources/bcc/src/cc/bcc_zip.c`
- Purpose: minimal ZIP reader for locating entries inside APK/JAR-style archives without full decompression support.
- Important symbols/configuration: internal structs mirror ZIP EOCD, central-directory, and local-file headers using `unaligned_uint16_t` / `unaligned_uint32_t`; only single-file, non-ZIP64, non-encrypted, non-streaming archives are accepted.
- Dependencies/integration: uses `open`, `lseek`, `mmap`, `munmap`; `bcc_zip_archive_open_and_find()` supports Android-style `"archive.zip!/entry"` paths.
- Risks: returns raw compressed entry bytes plus `compression` method, so callers must decompress themselves; unsupported features are rejected; arithmetic on `void *` (`archive->data + offset`) depends on GNU C extensions; close helpers assume non-null archive.
- Study notes: the parser searches backward for EOCD because of the variable-length comment; `find_entry_at_offset()` maps an arbitrary archive offset back to its containing entry, which is useful for embedded binary/source lookups.

## `sources/bcc/src/cc/bcc_zip.h`
- Purpose: public C interface for the ZIP helper implemented in `bcc_zip.c`.
- Important symbols/configuration: opaque `bcc_zip_archive`; `bcc_zip_entry` exposes compression method, non-NUL-terminated name, raw data pointer, data length, and archive-relative `data_offset`.
- Dependencies/integration: intended for BCC subsystems that need to inspect archive-contained artifacts, especially Android packaging conventions.
- Risks: API exposes pointers directly into an `mmap`ed archive, so entry data lifetime is tied to the archive handle; comments clearly state feature exclusions but the type system does not enforce them.
- Study notes: `open_and_find()` bakes in the `"!/"` path convention rather than separating archive parsing from path parsing.

## `sources/bcc/src/cc/bpf_module.cc`
- Purpose: core BPF compilation/load pipeline. It parses C/IR via Clang, optimizes LLVM IR, materializes BPF object sections, builds BTF metadata, creates maps, rewrites pseudo map FDs, and exposes loaded function/table metadata.
- Important symbols/configuration: `MyMemoryManager` captures emitted section buffers and symbol sizes during MCJIT finalization; debug flags drive IR/source/BTF dumping; `load_c()` / `load_string()` follow parse -> annotate/annotate_light -> `finalize()`; `bcc_func_load()` populates `bpf_prog_load_opts`, including BTF func/line info when available.
- Dependencies/integration: tightly coupled to LLVM MCJIT, Clang frontend (`ClangLoader`), libbpf wrappers, `BTF`, `ExportedFiles`, `TableStorage`, and `ProgFuncInfo`; `load_maps()` consumes `fake_fd_map_` emitted by the frontend and updates generated instructions in-place.
- Risks: heavy LLVM version branching increases maintenance cost; error handling is mostly `stderr` + `-1`; manual deep-copy/free logic when `rw_engine` is disabled is easy to break; map creation order for inner maps is stateful; program/tag dump logic writes to filesystem paths under `BCC_PROG_TAG_DIR`.
- Study notes: `finalize()` is the central path to trace; `load_btf()` only activates if both `.BTF` and `.BTF.ext` sections are present; `create_maps()` optionally attaches BTF type IDs to maps and handles pinned-map reopen/pin workflows.

## `sources/bcc/src/cc/bpf_module.h`
- Purpose: public C++ interface for `ebpf::BPFModule`, including debug flags, section representation, table accessors, and program load/attach operations.
- Important symbols/configuration: `sec_map_def` maps section name to `(bytes, size, section_id)`; debug flag enum includes `DEBUG_LLVM_IR`, `DEBUG_BPF`, `DEBUG_SOURCE`, and `DEBUG_BTF`; `BPFModule` exposes function metadata, table metadata, pretty-printer/scanner hooks, and `bcc_func_load/attach/detach`.
- Dependencies/integration: forward-declares LLVM classes and BCC internals, includes `table_storage.h` and `bcc_exception.h`; serves as the boundary between higher-level BCC APIs and LLVM/libbpf implementation files.
- Risks: many APIs return raw pointers into module-owned memory (`license()`, function starts, table desc strings); lifetime and mutability are not strongly signaled; several important behaviors (`annotate`, `finalize`, RW engine) are private and split across companion `.cc` files.
- Study notes: the header shows the main object model: one module owns compiled functions, section buffers, table descriptors, optional BTF, and map metadata.

## `sources/bcc/src/cc/bpf_module_rw_engine.cc`
- Purpose: host-side LLVM JIT that synthesizes `sscanf`/`snprintf` helpers for table key/value pretty-printing and parsing based on LLVM types.
- Important symbols/configuration: `bpf_module_rw_engine_enabled()` returns true here; `parse_type()` recursively turns LLVM structs/arrays/integers/pointers into format strings and argument lists; `make_reader()` and `make_writer()` emit runtime helper functions; `annotate()` binds them into `TableDesc` callbacks.
- Dependencies/integration: uses native LLVM target init, MCJIT, `IRBuilder`, and the `BPFModule` table-storage traversal; paired with `bpf_module.cc` through `annotate()` and `finalize_rw()`.
- Risks: unions and richer type constructs are unsupported; string-array parsing is complex and split across multiple `sscanf` calls because empty strings are a special case; many LLVM-version compatibility branches exist for opaque pointers and API churn.
- Study notes: this file is not about BPF bytecode generation; it generates host-machine helper code so BCC can render and parse map keys/values using the same inferred LLVM types.

## `sources/bcc/src/cc/bpf_module_rw_engine_disabled.cc`
- Purpose: stubbed-out alternative build when the RW engine is unavailable.
- Important symbols/configuration: `bpf_module_rw_engine_enabled()` returns false; `initialize_rw_engine()` and `cleanup_rw_engine()` are no-ops; `annotate()` hard-fails with `-1`.
- Dependencies/integration: selected at build/link time instead of the enabled implementation.
- Risks: any caller expecting key/leaf pretty-print or parse support must tolerate `annotate()` failure or use the light annotation path; behavior differences are compile-time, not runtime-configured.
- Study notes: this file exists to keep the main module code portable across environments where native MCJIT support is disabled.

## `sources/bcc/src/cc/bpffs_table.cc`
- Purpose: intended filesystem-backed `TableStorageImpl` for bpffs-like persistence, but currently only scaffolds the class and factory.
- Important symbols/configuration: defines `BpfFsTableStorage` plus nested iterator type, and `createBpfFsTableStorage()`.
- Dependencies/integration: includes `table_storage_impl.h` and returns a `TableStorage` initialized with this backend.
- Risks: every storage operation currently returns failure/null iterators, so the backend is effectively unimplemented; if linked into a path that expects persistence, it will silently provide a nonfunctional store.
- Study notes: this is a stub, not a partial implementation. The only meaningful behavior is construction of a `TableStorage` wrapper around a no-op backend.

## `sources/bcc/src/cc/clang/include/stdarg.h`
- Purpose: embedded raw-string copy of a minimal `stdarg.h` used by BCC’s virtual Clang include environment.
- Important symbols/configuration: defines `va_list`, `va_start`, `va_end`, `va_arg`, `__va_copy`, conditional `va_copy`, and `__gnuc_va_list`.
- Dependencies/integration: intended to be injected as header content for frontend compilation rather than compiled as a normal C header file on disk.
- Risks: this is a compatibility shim, so behavior depends on Clang/GCC builtin support; it deliberately includes a “hack” for `__GNUC_VA_LIST` to keep some system headers working.
- Study notes: the `R"********(... )********"` wrapper shows this file is stored as string content, not conventional source text.

## `sources/bcc/src/cc/common.cc`
- Purpose: shared utility implementations for CPU topology queries, `/proc` executable lookup, tracefs path discovery, and tracepoint format parsing into C structs.
- Important symbols/configuration: `read_cpu_range()`, `get_online_cpus()`, `get_possible_cpus()`, `get_pid_exe()`, `tracefs_path()`, `tracepoint_format_file()`, and `parse_tracepoint()`; internal `_get_field_kind()` and `get_enum_val_from_btf()` drive tracepoint field reconstruction.
- Dependencies/integration: uses libbpf BTF APIs to resolve enum constants like `TASK_COMM_LEN`; reads kernel tracepoint `format` files from tracefs/debugfs and converts them into source snippets consumed by the frontend.
- Risks: parsing is tightly coupled to the kernel tracepoint text format; `std::stoi` and file parsing assume well-formed input; `get_enum_val_from_btf()` only handles `BTF_KIND_ENUM`, not `ENUM64`; `get_pid_exe()` uses fixed buffer logic around `readlink()`.
- Study notes: the tracepoint parser inserts synthetic padding and rewrites `__data_loc` fields as `int data_loc_*`; it also normalizes small integer field types based on recorded size to avoid endian/offset mismatches.

## `sources/bcc/src/cc/common.h`
- Purpose: declarations for common utilities plus a `make_unique` compatibility shim for pre-C++14 builds.
- Important symbols/configuration: fallback template `make_unique`, CPU query functions, `get_pid_exe`, tracefs helpers, and `parse_tracepoint`.
- Dependencies/integration: lightweight header used across the C++ codebase for small shared helpers without pulling in full implementation details.
- Risks: declares `parse_tracepoint(std::istream&)` without including or forward-declaring `<istream>`, so successful compilation depends on transitive includes elsewhere.
- Study notes: this header is intentionally small; the most interesting part is the portability shim for `make_unique`, which avoids requiring newer standard library support.
