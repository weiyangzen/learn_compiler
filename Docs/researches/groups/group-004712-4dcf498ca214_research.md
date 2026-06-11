## `sources/elfutils/libdwfl/argp-std.c`
CLI helper that builds a standard `argp` parser for creating a `Dwfl` from executables, core files, live PIDs, proc maps, or kernel images. Key pieces are `options`, three `Dwfl_Callbacks` tables, `struct parse_opt`, and `parse_opt()`; it depends on libdwfl reporting/open APIs plus `argp`, `open`, and `__libdw_open_file`. Integration role is front-end session assembly before `dwfl_report_end`; risks/study points are the global `debuginfo_path`, the mode-exclusion logic (`-e` may combine with `--core`, most others may not), and explicit transfer of core `Elf`/fd ownership into `dwfl->user_core` for `dwfl_end()` cleanup.

## `sources/elfutils/libdwfl/bzip2.c`
Tiny build-time shim: defining `BZLIB` and including `gzip.c` reuses the gzip implementation for bzip2 with preprocessor-driven behavior. Dependency and integration are entirely textual/include based, so ABI behavior is inherited from `gzip.c`. Main study note is that changes in `gzip.c` implicitly affect bzip2 support too.

## `sources/elfutils/libdwfl/core-file.c`
Implements core-file module discovery and access: `elf_begin_rand()`, `dwfl_report_core_segments()`, `dwfl_elf_phdr_memory_callback()`, `core_file_read_eagerly()`, and `dwfl_core_file_report()` bridge core PT_LOAD/PT_NOTE data into libdwfl modules. It depends heavily on libelf/libdw/libdwfl internals, AUXV/NT_FILE notes, link-map reporting, and segment sniffing via `dwfl_segment_report_module()`. Integration role is core-driven module reconstruction; risks/study points are truncated segments, mmap vs pread behavior, the sentinel/error return conventions, and ordering logic that merges PT_LOAD discovery with `DT_DEBUG`/link-map modules while preserving link-map order.

## `sources/elfutils/libdwfl/cu.c`
Manages lazy CU/arange indexing inside a module. Important symbols are `addrarange()`, `intern_cu()`, `__libdwfl_nextcu()`, `arangecu()`, and `__libdwfl_addrcu()`, plus the lazy tree/sentinel scheme using `(void *) -1l`; dependencies are libdw aranges/CU iteration and `eu_tsearch`/`eu_tdestroy`. Integration role is address-to-CU and CU traversal support for higher-level source/DIE queries; risks/study points are invalid aranges, EOF-marker handling via `mod->lazycu`, and the fact that arange runs are coalesced by CU rather than preserving every raw range.

## `sources/elfutils/libdwfl/debuginfod-client.c`
Optional debuginfod bridge enabled by `ENABLE_LIBDEBUGINFOD`. It lazily `dlopen`s `DEBUGINFOD_SONAME` once, caches function pointers, and exposes executable/debuginfo lookup helpers guarded by `dwfl->debuginfod_lock`; dependencies are `pthread_once`, `dlsym`, and the libdebuginfod API. Integration role is a fallback build-id fetch path used by build-id resolution code; risks/study points are silent disablement if any symbol is missing and the requirement that callers respect the lock/ownership model.

## `sources/elfutils/libdwfl/derelocate.c`
Provides reverse-relocation helpers so debug-derived addresses can be mapped back to relocatable-section-relative addresses and sections. Core symbols are `cache_sections()`, `find_section()`, `dwfl_module_relocations()`, `dwfl_module_relocation_info()`, `dwfl_module_relocate_address()`, and `dwfl_module_address_section()`; it depends on ELF section scanning, relocation application helpers, and module type (`ET_REL`/`ET_DYN`/`ET_EXEC`). Integration role is validation/address-section lookup for relocatable objects; risks/study points are the cached sorted section ranges, inclusive end handling, deferred relocation of target sections on first access, and dependence on callbacks for relocatable section addresses.

## `sources/elfutils/libdwfl/dwfl_addrdie.c`
Thin top-level wrapper from process address to CU DIE via `dwfl_addrmodule()` and `dwfl_module_addrdie()`. Dependency surface is just those two APIs and `libdwflP.h`. Integration role is convenience API; risk/study note is that all semantics and error behavior are inherited from module lookup and module DWARF resolution.

## `sources/elfutils/libdwfl/dwfl_addrdwarf.c`
Thin wrapper returning a `Dwarf *` for the module containing an address. It depends on `dwfl_addrmodule()` and `dwfl_module_getdwarf()`, and exports the bias through the latter. Integration role is address-scoped DWARF access; study note is that no extra validation is added here.

## `sources/elfutils/libdwfl/dwfl_addrmodule.c`
Minimal helper that resolves an address to a `Dwfl_Module *` through `dwfl_addrsegment()`. Dependency is the segment lookup infrastructure, not shown here. Integration role is the common first step for address-oriented APIs; risk is entirely delegated to segment table correctness.

## `sources/elfutils/libdwfl/dwfl_begin.c`
Session constructor for `Dwfl`. It validates libelf initialization with `elf_version()`, allocates/zeros `Dwfl`, stores callbacks, seeds `offline_next_address`, and initializes the debuginfod lock. Integration role is the root of most libdwfl workflows; study note is that lock initialization occurs after allocation logic, so correctness depends on `dwfl` being valid at that point.

## `sources/elfutils/libdwfl/dwfl_build_id_find_debuginfo.c`
Implements build-id-based separate debuginfo lookup for both main debug files and `gnu_debugaltlink` alternate files. Key flow is `dwfl_build_id_find_debuginfo()` calling `__libdwfl_open_by_build_id()` / `__libdwfl_open_mod_by_build_id()`, opening the file early, and validating its build-id before caching `mod->alt_elf` or `mod->debug.elf`. Integration role is a `find_debuginfo` callback path; risks/study points are the two modes (`mod->dw != NULL` vs not), ownership backdoors into module state, and explicit mismatch cleanup that clears returned filenames and resets `errno`.

## `sources/elfutils/libdwfl/dwfl_build_id_find_elf.c`
Implements build-id-based main ELF lookup, including the core-file executable override and optional debuginfod fallback. Important symbols are `__libdwfl_open_by_build_id()`, `__libdwfl_open_mod_by_build_id()`, and `dwfl_build_id_find_elf()`; dependencies are build-id path layout under `.build-id/`, callback-provided debuginfo paths, `realpath`, libelf open helpers, and optionally debuginfod. Integration role is the standard `find_elf` callback for offline/core cases; risks/study points are strict build-id length bounds, only searching absolute directories, and the use of `mod->main.valid` as an “authoritative build-id” marker even when no file was opened.

## `sources/elfutils/libdwfl/dwfl_cumodule.c`
Casts a libdwfl-returned CU DIE back to its owning `Dwfl_Module`. It depends on the internal layout where `struct dwfl_cu` embeds/aliases the exposed `Dwarf_Die`. Integration role is convenience reverse-mapping; study note is that this relies on libdwfl-owned DIE objects, not arbitrary libdw DIEs.

## `sources/elfutils/libdwfl/dwfl_dwarf_line.c`
Maps a `Dwfl_Line` wrapper back to the underlying `Dwarf_Line` and returns the module’s DWARF bias. It depends on `dwfl_linecu()`, CU line tables, and `dwfl_adjusted_dwarf_addr()`. Integration role is a bridge from libdwfl line objects to raw libdw line state; risk is that it assumes `line->idx` indexes a populated CU line table.

## `sources/elfutils/libdwfl/dwfl_end.c`
Global teardown for a `Dwfl` session. It ends debuginfod, unregisters stacktrace tracking, frees process state, lookup tables, sysroot, modules, and user-core resources, then frees the `Dwfl` itself. Integration role is ownership sink for many earlier backdoors (`user_core`, modules, process); study note is the cleanup order, especially module destruction before final `Dwfl` free and shared core `Elf`/fd ownership.

## `sources/elfutils/libdwfl/dwfl_error.c`
Implements thread-local libdwfl error storage and message rendering. Key pieces are `global_error`, `canonicalize()`, `__libdwfl_seterrno()`, `dwfl_errno()`, static message tables built from `DWFL_ERRORS`, and `dwfl_errmsg()` dispatching to errno/libelf/libdw message providers. Integration role is cross-library error normalization; risks/study points are that `dwfl_errno()` and `dwfl_errmsg(0/-1)` consume the stored error and that canonicalization folds current `errno`/`elf_errno()`/`dwarf_errno()` into packed `Dwfl_Error` values.

## `sources/elfutils/libdwfl/dwfl_frame.c`
Core process/thread/frame attachment and unwinding driver. Important symbols are `dwfl_attach_state()`, `dwfl_getthreads()`, `dwfl_getthread_frames()`, `dwfl_thread_getframes()`, `state_fetch_pc()`, `state_alloc()`, and `__libdwfl_process_free()`; dependencies include EBL ABI metadata, backend register counts, unwind internals, and callback contracts for thread enumeration/register seeding/detach. Integration role is stack walking for live processes or cores; risks/study points are cached attach errors, architecture/backend discovery heuristics, callback-driven lifetime rules, and the frame-state machine (`PC_SET`, `PC_ERROR`, `PC_UNDEFINED`).

## `sources/elfutils/libdwfl/dwfl_frame_pc.c`
Returns normalized PC and activation semantics for a frame. It depends on `ebl_normalize_pc()`, frame unwind state, and signal-frame tracking. Integration role is a consumer-facing unwind accessor; risk/study point is that computing `isactivation` may trigger lazy unwinding of the next frame.

## `sources/elfutils/libdwfl/dwfl_frame_regs.c`
Handles initial register injection and register reads for unwind state. Key symbols are `dwfl_thread_state_registers()`, `dwfl_thread_state_register_pc()`, `dwfl_frame_reg()`, and the stable-ABI callback adapter `__libdwfl_set_initial_registers_thread()`; dependencies are frame register getters/setters and special sentinel register numbers `-1`/`-2`. Integration role is glue between backend/thread callbacks and libdwfl frame state; risks/study points are AArch64 PAC mask special handling and error mapping for invalid/unknown registers.

## `sources/elfutils/libdwfl/dwfl_getdwarf.c`
Module iterator adaptor that passes both `Dwarf *` and DWARF bias into a caller callback. It depends on `dwfl_getmodules()` plus `dwfl_module_getdwarf()`. Integration role is convenience traversal over module DWARF state; study note is that module callbacks are invoked even when `dwfl_module_getdwarf()` returns `NULL`, leaving failure policy to the callback/user.

## `sources/elfutils/libdwfl/dwfl_getmodules.c`
Implements module iteration with resumable offsets. Important logic is the dual offset encoding: linked-list mode uses low bits `01`, lookup-array mode uses `10`, and callbacks may switch iteration mode by populating `dwfl->lookup_module`. Integration role is the base iterator for many public APIs; risks/study points are the opaque offset encoding contract and dependency on lookup table consistency when continuing iteration.

## `sources/elfutils/libdwfl/dwfl_getsrc.c`
Top-level address-to-source lookup wrapper. It depends on `dwfl_addrmodule()` and `dwfl_module_getsrc()`. Integration role is the simplest source-location entrypoint; no local policy beyond delegation.

## `sources/elfutils/libdwfl/dwfl_getsrclines.c`
Ensures CU source lines are loaded, then returns `nlines`. It depends on the internal `__libdwfl_cu_getsrclines()` loader and the `struct dwfl_cu` wrapper. Integration role is a CU-scoped prefetch/count API; risk/study point is that it trusts the CU wrapper cast from `Dwarf_Die *`.

## `sources/elfutils/libdwfl/dwfl_line_comp_dir.c`
Returns `DW_AT_comp_dir` from the CU owning a `Dwfl_Line`. Dependencies are `dwfl_linecu()`, `dwarf_attr()`, and `dwarf_formstring()`. Integration role is source-path context lookup; risk is minimal and inherited from CU validity.

## `sources/elfutils/libdwfl/dwfl_linecu.c`
Converts a `Dwfl_Line` back to its owning CU DIE using the inline helper `dwfl_linecu_inline()`. Integration role is another convenience bridge from line wrappers to raw libdw structures. Study note: this file exists mainly to provide the exported function body rather than the inline version.

## `sources/elfutils/libdwfl/dwfl_lineinfo.c`
Exposes filename, adjusted address, line/column, mtime, and length for a `Dwfl_Line`. It depends on internal CU line tables and validates `info->file < info->files->nfiles`, mapping failures to invalid-DWARF errors. Integration role is the main line-record accessor; risk/study point is that malformed DWARF file indices are explicitly guarded here.

## `sources/elfutils/libdwfl/dwfl_linemodule.c`
Returns the module owning a `Dwfl_Line`. Dependency is `dwfl_linecu()`. Integration role is simple reverse-mapping; behavior is trivial except for null handling.

## `sources/elfutils/libdwfl/dwfl_module.c`
Owns module lifecycle and report-begin/report-end GC behavior. Important symbols are `__libdwfl_module_free()`, `dwfl_report_begin()`, `dwfl_report_module()`, and `dwfl_report_end()`; dependencies include search-tree cleanup, Dwarf/Elf/CFI/EBL ownership, and the lookup-table invalidation strategy. Integration role is central module registry maintenance; risks/study points are shared-resource shutdown ordering, moving reused modules in list order, and the mark/sweep reporting model via `gc`.

## `sources/elfutils/libdwfl/dwfl_module_addrdie.c`
Module-scoped address-to-CU-DIE lookup. It first ensures DWARF is loaded, then uses `__libdwfl_addrcu()` and maps any `Dwfl_Error` into the global error slot. Integration role is the per-module implementation behind `dwfl_addrdie()`; risk is inherited from CU/arange logic.

## `sources/elfutils/libdwfl/dwfl_module_addrname.c`
Very small convenience wrapper that returns only the symbol name by calling `dwfl_module_addrinfo()`. Dependencies and semantics come from the fuller addrinfo implementation. Integration role is a simplified symbol-name API.

## `sources/elfutils/libdwfl/dwfl_module_addrsym.c`
Implements symbol selection for an address, including sized vs sizeless labels, binding preference, section matching, and resolved-function-descriptor handling. Key pieces are `same_section()`, `binding_value()`, `try_sym_value()`, `search_table()`, and `__libdwfl_addrsym()`; dependencies include symbol-table access via `__libdwfl_getsym()`, relocation bias helpers, and section lookup for ET_REL/non-ET_REL cases. Integration role is the core address-to-symbol resolver for both old `addrsym` and newer `addrinfo`; risks/study points are the multi-table ordering assumptions, sizeless-symbol fallback heuristics, and the distinction between adjusted `st_value` vs resolved runtime value.

## `sources/elfutils/libdwfl/dwfl_module_build_id.c`
Caches and reports a module build-id, with versioned ABI compatibility. Important logic is `__libdwfl_find_build_id()` plus `dwfl_module_build_id()` negative-result caching (`build_id_len = -1`) and compatibility shim `_compat_vaddr_at_end_...`. Integration role is authoritative build-id retrieval for lookup/validation paths; study note is that the stored `vaddr` is bias-adjusted for main-file use, but compatibility ABI used a different convention.

## `sources/elfutils/libdwfl/dwfl_module_dwarf_cfi.c`
Returns DWARF CFI for a module and ensures the CFI object is wired to the module’s EBL backend through `__libdwfl_set_cfi()`. Dependencies are `dwarf_getcfi()`, module DWARF loading, and EBL acquisition. Integration role is unwind metadata access from `.debug_frame`; risk/study point is that backend acquisition failure can destroy newly created EH CFI objects on the EH path and cache nothing.

## `sources/elfutils/libdwfl/dwfl_module_eh_cfi.c`
Returns EH-frame CFI for a module after ensuring the main ELF is open. It depends on `__libdwfl_getelf()`, `dwarf_getcfi_elf()`, address-bias helpers, and shared `__libdwfl_set_cfi()` logic. Integration role is unwind metadata access from `.eh_frame`; risk/study point is that it surfaces cached ELF-open failure directly.

## `sources/elfutils/libdwfl/dwfl_module_getdwarf.c`
Main module loader/orchestrator for ELF, debuginfo, symtabs, alt debug files, dynsym fallbacks, `.gnu_debugdata`, relocations, and prelink synchronization. Important subsystems are `open_elf_file()`, `open_elf()`, `mod_verify_build_id()`, `find_prelink_address_sync()`, `find_debuginfo()`, `find_debug_altlink()`, `load_symtab()`, `find_dynsym()`, `find_aux_sym()`, `find_symtab()`, `load_dw()`, `find_dw()`, and the exported `dwfl_module_getdwarf()/getsymtab()/getsymtab_first_global()`. Integration role is the central lazy-loading backend for almost every higher-level API; risks/study points are extensive fallback/state caching, compressed-section handling, ET_REL relocation dependencies, prelink heuristics, fd lifetime shortening via `ELF_C_FDREAD`, and multiple “backdoor” writes into module state to avoid reopening validated files.

## `sources/elfutils/libdwfl/dwfl_module_getelf.c`
Exports the main `Elf *` for a module and, for ET_REL modules, opportunistically applies relocations before handing it out. It depends on `__libdwfl_getelf()`, EBL acquisition, and `__libdwfl_relocate()`. Integration role is raw-ELF access with libdwfl-specific relocation semantics; risk/study point is that this mutates module relocation state and may partially relocate both main and debug files.

## `sources/elfutils/libdwfl/dwfl_module_getsrc.c`
Per-module PC-to-line lookup. It loads DWARF, resolves CU via `__libdwfl_addrcu()`, ensures line tables, then binary-searches sorted line records using module-relative addresses and suppresses end-sequence hits. Integration role is the core implementation behind `dwfl_getsrc()`; risks/study points are dependence on sorted line tables and the subtle “last line <= addr unless it is end_sequence” rule.

## `sources/elfutils/libdwfl/dwfl_module_getsrc_file.c`
Searches all CUs for source lines matching a filename and optional line/column, returning one best match per file. Dependencies are CU iteration, source-line loading, basename vs full-path comparison, and dynamic result array growth. Integration role is reverse source lookup; risks/study points are ambiguity from basename-only matching, per-file replacement heuristics for “better” matches, and explicit invalid-DWARF checks on file indices.

## `sources/elfutils/libdwfl/dwfl_module_getsym.c`
Fetches symbol-table entries from main and auxiliary symbol tables while normalizing indices across local/global partitions. Key logic is `__libdwfl_getsym()`, which chooses main vs aux table, handles `SHN_XINDEX`, resolves function values through EBL when requested, applies ET_REL relocation or module bias, and returns names from validated string data. Integration role is the primitive symbol accessor used by address/symbol queries; risks/study points are the combined-table index arithmetic, dependence on prior symtab caching, and the split between “resolved runtime value” and adjusted/raw `st_value`.

## `sources/elfutils/libdwfl/dwfl_module_info.c`
Returns cached metadata about a module: user data slot, address bounds, DWARF/symbol biases, and main/debug filenames. It depends only on stored module state and bias helpers. Integration role is a cheap introspection API; study note is that bias outputs use `-1` when the relevant file state has not been loaded yet.

## `sources/elfutils/libdwfl/dwfl_module_nextcu.c`
Module-scoped CU iterator. It ensures DWARF is loaded, then delegates to `__libdwfl_nextcu()` and returns the module’s DWARF bias. Integration role is the public wrapper around lazy CU interning/traversal; error behavior is a thin mapping layer.

## `sources/elfutils/libdwfl/dwfl_module_register_names.c`
Enumerates backend register metadata for a module using EBL. It depends on `__libdwfl_module_getebl()` and repeated `ebl_register_info()` calls, first to get `nregs`, then to fill names/set/prefix/bits/type. Integration role is architecture register introspection; risks/study points are backend completeness and callback-defined stop semantics.

## `sources/elfutils/libdwfl/dwfl_module_report_build_id.c`
Stores externally supplied build-id data on a module before the ELF file is known. It validates address range when `vaddr != 0`, refuses conflicting data once `main.elf` exists, copies the bytes, and updates module cache fields. Integration role is a reporting-side hint API used by memory/core sniffers; risk/study point is that post-ELF reports are only allowed as exact no-ops.

## `sources/elfutils/libdwfl/dwfl_module_return_value_location.c`
Delegates return-value location computation for a function type DIE to the EBL backend. It depends on `__libdwfl_module_getebl()` and `ebl_return_value_location()`, translating backend/libdw negative returns into libdwfl error codes. Integration role is ABI-specific call/return introspection; study note is the explicit split between weird-type, libdw, and libebl failures.

## `sources/elfutils/libdwfl/dwfl_nextcu.c`
Cross-module CU iterator. It walks module lists, loads DWARF on demand, skips `DWFL_E_NO_DWARF` modules, and returns CU DIEs with the proper module DWARF bias. Integration role is the global CU traversal API; risks/study points are mixed loaded/unloaded-module traversal and propagation of the first non-`NO_DWARF` module error.

## `sources/elfutils/libdwfl/dwfl_onesrcline.c`
Returns the `idx`th `Dwfl_Line` for a CU after ensuring line tables are loaded. It depends on `__libdwfl_cu_getsrclines()` and validates the index against `nlines`, mapping failures to invalid-line-index DWARF errors. Integration role is indexed line access within a CU; risk is mainly the wrapper cast from `Dwarf_Die *`.

## `sources/elfutils/libdwfl/dwfl_report_elf.c`
Reports a module from an actual ELF file or fd, including ET_REL synthetic layout and ET_EXEC/ET_DYN/PT_LOAD span calculation. Core logic is `__libdwfl_elf_address_range()` and `__libdwfl_report_elf()`, with versioned public wrapper `dwfl_report_elf()` and compatibility ABI. Integration role is explicit ELF-to-module registration; risks/study points are mutating section headers for ET_REL layout, overlap detection when the same range/name maps inconsistently, and the significance of `add_p_vaddr` in base/bias computation.

## `sources/elfutils/libdwfl/dwfl_segment_report_module.c`
Large memory-sniffing implementation that reconstructs modules from mapped segments or core memory. Important subsystems are program-header decoding, PT_NOTE build-id extraction, NT_FILE pathname matching, PT_DYNAMIC/DT_SONAME parsing, optional sysroot-aware opening, build-id validation via `invalid_elf()`, reporting through `dwfl_report_module()`, and optional eager materialization into an in-memory `Elf`. Integration role is the bridge from raw memory maps/core segments to normal module objects; risks/study points are cross-endian/unaligned decoding, partial/truncated mappings, heuristics for executable vs PIE vs DSO naming, build-id conflicts with link-map entries, and careful cleanup via the memory callback’s `ndx == -1` convention.

## `sources/elfutils/libdwfl/dwfl_set_sysroot.c`
Stores a canonical sysroot prefix used later for path rebasing in segment/core lookups. It depends on `realpath`, `stat`, and string formatting, requiring the resolved path to be a directory and normalizing it with a trailing slash. Integration role is configuration for later file opening in `dwfl_segment_report_module()`; risk/study point is that failure paths return `-1` via plain `errno`, not libdwfl error codes.

## `sources/elfutils/libdwfl/dwfl_validate_address.c`
Checks that an address belongs to a module and that adding an offset stays relocatable within the same relocation base/section. It depends on `dwfl_addrmodule()` and `dwfl_module_relocate_address()`. Integration role is validation for relative address arithmetic; study note is that for offsets it compares relocation-section indices, not just module bounds.

## `sources/elfutils/libdwfl/dwfl_version.c`
Returns the build’s `PACKAGE_VERSION` string. Dependency is just configuration headers. Integration role is trivial implementation-version reporting; no notable risks beyond compile-time configuration correctness.
