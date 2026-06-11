## `sources/binutils-gdb/gdb/skip.c`
- Purpose: implements GDB’s `skip` facility for suppressing stepping into selected files/functions, including CLI commands, persistence (`save skip`), matching logic, and selftests for globbed file rules.
- Core state is `skiplist_entries` (`std::list<skiplist_entry>`) plus `highest_skiplist_entry_num`; each `skiplist_entry` stores file/function selectors, glob/regexp mode, precompiled regexes, enable state, and a stable numeric id.
- File matching has two paths: exact-ish filename matching via `do_skip_file_p`, and glob matching via `do_skip_gfile_p`; glob patterns are translated by `glob_to_regexp`, with custom handling for `**`, bracket expressions, path separators, case-insensitive filesystems, and DOS separators.
- Important helpers are `glob_bracket_expr::{parse,to_string,end}`, `sanitize_range`, `character_class_matches_dir_separator`, and `do_skip_gfile_p`; these exist to preserve `fnmatch`-like semantics while moving implementation to regex matching.
- CLI integration is broad: `skip`, `skip file`, `skip function`, `skip enable`, `skip disable`, `skip delete`, `info skip`, and `save skip`; option parsing uses `gdb::option` definitions in `skip_option_defs`, and completion is wired through `skip_command_completer`/`complete_skip_number`.
- Runtime integration point is `function_name_is_marked_for_skip`, which is the exported predicate used by step control to decide whether a frame/function should be auto-skipped.
- Debug/configuration hook is maintenance setting `set debug skip`, backed by `debug_skip` and `skip_debug_printf`.
- Tests are embedded under `GDB_SELF_TEST`; `test_skip_gfile_matching` exercises many edge cases: `**`, regex-special literals, bracket ranges, character classes, absolute paths, leading dots, case-insensitive filesystems, and DOS separators.
- Risks: behavior is platform-conditional (`HAVE_CASE_INSENSITIVE_FILE_SYSTEM`, `HAVE_DOS_BASED_FILE_SYSTEM`), so correctness depends on compile-time host assumptions; `glob_to_regexp` is subtle and easy to regress if range/path semantics change.
- Study notes: this file is both user-facing command plumbing and low-level pathname semantics; the most important code paths are `glob_to_regexp`, `do_skip_gfile_p`, and `function_name_is_marked_for_skip`.

## `sources/binutils-gdb/gdb/skip.h`
- Purpose: public declaration for skip-query functionality used elsewhere in GDB stepping logic.
- Exposes only `function_name_is_marked_for_skip (const char *, const symtab_and_line &)`, keeping all skiplist storage and CLI machinery private to `skip.c`.
- Dependency surface is intentionally tiny: only forward-declares `symtab_and_line`.
- Integration role: acts as the boundary between step-control code and skip subsystem implementation.
- Study note: this header shows the subsystem is queried by function name plus source location, which explains why `skip.c` supports combined file-and-function predicates.

## `sources/binutils-gdb/gdb/sol-thread.c`
- Purpose: Solaris user-thread support layer that sits above procfs and below generic GDB target code, translating between Solaris user threads and LWPs through `libthread_db`.
- Main class is `sol_thread_target : target_ops`; it overrides thread-sensitive operations such as `wait`, `resume`, `fetch_registers`, `store_registers`, `thread_alive`, `update_thread_list`, `detach`, `mourn_inferior`, and `get_ada_task_ptid`.
- Dynamic dependency on `libthread_db.so.1` is resolved at runtime with `dlopen`/`dlsym`; all `td_*` entry points are stored as function pointers like `p_td_ta_new`, `p_td_thr_get_info`, `p_td_thr_getgregs`, etc.
- Key translation helpers are `thread_to_lwp` and `lwp_to_thread`, which map GDB `ptid_t` between Solaris thread IDs and kernel LWPs, including handling inactive/terminated threads.
- Lower-half `proc_service` callbacks (`ps_pdread`, `ps_lgetregs`, `ps_pglobal_lookup`, etc.) provide the services `libthread_db` expects; these mostly forward into normal GDB memory/register access.
- Activation path is `check_for_thread_db`, triggered from `sol_thread_new_objfile` observer after shared libraries are known; on success it pushes `sol_thread_ops` onto the target stack and refreshes thread state.
- Command integration adds maintenance command `info sol-threads`, implemented via `info_solthreads` and `info_cb`, iterating threads with `p_td_ta_thr_iter`.
- Important state is global/static: `main_ph`, `main_ta`, `sol_thread_active`; this reflects old target architecture and means support is per-current inferior/session, not nicely encapsulated.
- Risks: many functions call `error()` on mapping failures, so unexpected library/runtime states can abort user commands; global mutable state and runtime symbol resolution make this subsystem fragile and Solaris-specific.
- Study notes: understand the layering first: generic GDB thread ops -> `sol_thread_target` -> procfs target; then separately `libthread_db` -> `ps_*` callbacks -> GDB/procfs.

## `sources/binutils-gdb/gdb/sol2-tdep.c`
- Purpose: Solaris target-dependent ABI helpers, mainly for signal trampolines, shared-library resolver skipping, and Solaris core-file PTID formatting.
- `sol2_pc_in_sigtramp` and `sol2_sigtramp_p` recognize Solaris signal trampoline routines by symbol name (`sigacthandler`, `ucbsigvechandler`, `__sighndlr`).
- `sol2_skip_solib_resolver` detects the Solaris runtime binder symbol `elf_bndr` and, when hit, returns caller PC so stepping can skip past resolver frames.
- `sol2_core_pid_to_str` customizes core-file thread/process display, distinguishing LWPs, fake `<core>` PIDs, and normal process IDs.
- `sol2_init_abi` wires these behaviors into `gdbarch` via `set_gdbarch_skip_solib_resolver` and `set_gdbarch_core_pid_to_str`.
- Dependencies are on frame APIs, minimal-symbol lookup, current program space, and inferior metadata.
- Risk: sigtramp detection is name-based, so stripped binaries or libc changes could affect behavior.
- Study note: this file is small but central to Solaris ABI glue because it plugs directly into architecture hooks rather than the target stack.

## `sources/binutils-gdb/gdb/sol2-tdep.h`
- Purpose: declarations for Solaris ABI hooks implemented in `sol2-tdep.c`.
- Exposes `sol2_sigtramp_p` and `sol2_init_abi`.
- Depends on `frame_info_ptr` and `gdbarch_info` types from broader GDB headers.
- Integration role: lets Solaris OSABI initializers connect signal-trampoline recognition and architecture setup.
- Study note: this header confirms the file’s public surface is intentionally narrow and architecture-focused.

## `sources/binutils-gdb/gdb/solib-aix.c`
- Purpose: AIX shared-library support implementing `solib_ops`, including loader-list parsing, section relocation, archive-member opening, and TOC lookup.
- Main implementation type is `aix_solib_ops : solib_ops`; its factory is `make_aix_solib_ops`.
- Loader metadata is modeled by `lm_info_aix` with filename/member name and relocated `.text`/`.data` addresses/sizes; per-inferior cache lives in `solib_aix_inferior_data` keyed by `registry<inferior>::key`.
- Shared-library discovery comes from `TARGET_OBJECT_LIBRARIES_AIX`, expected as XML; `solib_aix_parse_libraries` parses `<library-list-aix>` if Expat is enabled, otherwise a dummy implementation warns once and returns empty.
- Relocation logic is AIX/XCOFF-specific: `relocate_section_addresses` adjusts `.text`, `.data`, and `.bss`; `.bss` uses `.data` relocation plus `solib_aix_bss_data_overlap` to compensate for linker-produced overlap anomalies.
- `create_inferior_hook` relocates the main executable using the first loader entry; `current_sos` skips that first entry and synthesizes names like `"/lib/libc.a(shr.o)"`.
- `bfd_open` handles the AIX archive-member naming convention by splitting `archive(member)`, resolving sysroot-aware path via `solib_find`, opening the archive, then selecting the member BFD.
- `solib_aix_get_toc_value` computes TOC addresses from the `.data` section plus `xcoff_get_toc_offset`, which is ABI-relevant for Power/AIX code.
- Observer integration: `solib_aix_normal_stop_observer` clears cached loader info after each resume/stop because the loader list may have changed.
- Risks: heavy dependence on target XML quality and XCOFF/AIX loader conventions; malformed archive-member names or missing XML support degrade functionality significantly.
- Study notes: the most important concepts are “main executable is stored as library_list[0]” and “AIX shared objects are often archive members, not plain `.so` files”.

## `sources/binutils-gdb/gdb/solib-aix.h`
- Purpose: public AIX solib declarations.
- Exposes `make_aix_solib_ops` and `solib_aix_get_toc_value`.
- Depends on `solib.h` types such as `solib_ops_up` and `program_space`.
- Integration role: used by AIX target/ABI setup and by code needing TOC lookup for a PC.
- Study note: the TOC helper being public signals that AIX relocation support is consumed outside the solib implementation itself.

## `sources/binutils-gdb/gdb/solib-darwin.c`
- Purpose: Darwin/Mach-O shared-library support, with dyld image-list discovery, PIE rebasing, solib-event breakpoint setup, and fat-binary BFD handling.
- Main implementation type is `darwin_solib_ops : solib_ops`; factory is `make_darwin_solib_ops`.
- Per-program-space state is `darwin_info`, storing `all_image_addr` plus cached `gdb_dyld_all_image_infos`; it is keyed via `registry<program_space>::key`.
- Solib discovery reads `dyld_all_image_infos` either from `TARGET_OBJECT_DARWIN_DYLD_INFO` or by locating `_dyld_all_image_infos` in dyld at process startup; `darwin_load_image_infos` decodes the target-side struct.
- `current_sos` iterates dyld image entries in inferior memory, validates Mach-O headers, skips the executable image, reads path strings, and emits `solib` entries carrying `lm_info_darwin(load_addr)`.
- `create_inferior_hook` handles several jobs: find dyld metadata, validate supported dyld versions, relocate the main executable for PIE, and set the dyld notifier breakpoint with special handling when dyld has not yet relocated itself.
- `relocate_section_addresses` is simple image-base rebasing: add `lm_addr` to section bounds and track `so.addr_low/high` for display.
- `bfd_open` uses `solib_find`, opens the file, extracts the correct architecture from Mach-O fat binaries via `gdb_bfd_mach_o_fat_extract`, and normalizes the returned filename.
- Dependencies are strong on Mach-O/BFD internals (`bfd_mach_o_lookup_command`, Mach-O headers, fat extraction), target memory reads, and per-thread register state for initial dyld location.
- Risks: startup handling is timing-sensitive; if stopped before dyld initialization, some addresses are guessed/reconstructed and may be wrong on unusual loaders or remote targets.
- Study notes: separate the two discovery modes mentally: “remote object gives dyld info directly” versus “inferior is at dyld entry and GDB reverse-engineers dyld base/symbols”.

## `sources/binutils-gdb/gdb/solib-darwin.h`
- Purpose: public constructor declaration for Darwin solib support.
- Exposes `make_darwin_solib_ops`.
- Depends only on `solib.h`.
- Integration role: selected by Darwin target/OSABI code to install Mach-O-aware `solib_ops`.
- Study note: the header is intentionally minimal because Darwin-specific state is internal to the `.c` file.

## `sources/binutils-gdb/gdb/solib-dsbt.c`
- Purpose: shared-library handling for TI C6X DSBT executables, including main executable relocation, link-map traversal, and runtime-loader breakpoint installation.
- Main implementation type is `dsbt_solib_ops : solib_ops`; factory is `make_dsbt_solib_ops`.
- ABI-specific data structures mirror target memory layouts: `ext_elf32_dsbt_loadmap`/`int_elf32_dsbt_loadmap`, `dbst_ext_link_map`, and `lm_info_dsbt`. These are binary-tooling critical because they decode loader-owned relocation metadata directly from target memory.
- Per-program-space cache is `dsbt_info`, storing the relocated main executable info, initial exec/interpreter loadmaps, cached `lm_base`, main link-map address, and interpreter text/PLT bounds.
- `decode_loadmap`, `fetch_loadmap`, and `displacement_from_map` are the core relocation helpers; `dsbt_relocate_main_executable` uses them to compute per-section offsets and call `objfile_relocate`.
- `lm_base` finds the DSBT link-map chain using `_GLOBAL_OFFSET_TABLE_ + GOT_MODULE_OFFSET` or `DT_PLTGOT`, then dereferences target memory to find the first `link_map`.
- `current_sos` walks the target’s `link_map` chain, skips DSBT index 0 (main executable), fetches each module’s loadmap and pathname, and creates `solib` nodes with `lm_info_dsbt`.
- `enable_break` opens the interpreter from `.interp`, relocates its `.text`/`.plt` ranges, finds `_dl_debug_state`, relocates it via the interpreter loadmap, and installs a solib-event breakpoint.
- `create_inferior_hook` performs the two required bootstraps: relocate main executable first, then enable runtime-loader breakpoints.
- Configuration: maintenance variable `solib-dsbt` toggles internal debug prints; displayed through `show_dsbt_debug`.
- Risks: `dsbt_get_initial_loadmaps` appears to read `"exec"` twice when fetching exec/interpreter loadmaps, which is suspicious from the visible code alone; this path is highly target-format-sensitive and prone to break if loader structs diverge.
- Study notes: this file is structurally close to other FDPIC solib handlers, but the DSBT-specific GOT/link-map conventions are the key difference to internalize.

## `sources/binutils-gdb/gdb/solib-dsbt.h`
- Purpose: public constructor declaration for DSBT solib support.
- Exposes `make_dsbt_solib_ops`.
- Depends on `solib.h`.
- Integration role: allows TI C6X/DSBT target code to install this specialized `solib_ops`.
- Study note: no public helpers are exported, so all DSBT ABI decoding is intentionally private to the implementation file.

## `sources/binutils-gdb/gdb/solib-frv.c`
- Purpose: FR-V FDPIC shared-library support, covering loadmap decoding, executable relocation, runtime-loader breakpoint setup, GOT discovery, and canonical function-descriptor lookup.
- Main implementation type is `frv_solib_ops : solib_ops`; factory is `make_frv_solib_ops`.
- ABI-relevant structures decode target memory directly: `ext_elf32_fdpic_loadmap`, `int_elf32_fdpic_loadmap`, `ext_link_map`, and `lm_info_frv`; `lm_info_frv` also caches dynamic symbols/relocations for descriptor resolution.
- Global/static cache is used instead of per-pspace storage: `main_executable_lm_info`, `lm_base_cache`, `main_lm_addr`, `interp_*_sect_*`, and `enable_break2_done`. This is an older style and less isolated than newer registry-based code.
- `fetch_loadmap`, `displacement_from_map`, and `frv_relocate_main_executable` provide the relocation pipeline; the executable is relocated by recomputing section offsets from the FDPIC loadmap.
- `current_sos` traverses the runtime linker `link_map` via `_GLOBAL_OFFSET_TABLE_ + 8`, skips the main executable by comparing GOT values, and constructs `solib` entries containing loadmap, GOT value, and link-map address.
- There are two breakpoint strategies: `enable_break` sets an entry-point breakpoint as an initial fallback, while `enable_break2` inspects the interpreter, finds `_dl_debug_addr`, follows `r_debug.r_brk`, resolves a function descriptor entry point, and installs a precise solib-event breakpoint.
- FDPIC-specific exported helpers are substantial: `frv_fdpic_find_global_pointer`, `frv_fdpic_find_canonical_descriptor`, and `frv_fetch_objfile_link_map`; these are used to recover GOT values, canonical descriptors, and TLS-relevant link-map addresses.
- The descriptor search scans dynamic relocations for `R_FRV_FUNCDESC`, then dereferences GOT entries in the inferior to validate matching entry point and GOT value.
- Risks: heavy use of process-global state, multiple low-level memory dereferences, and dynamic relocation caching make this code fragile under multiple inferiors or unusual loader states.
- Study notes: the two hard parts are FDPIC relocation semantics and FR-V function descriptors; understanding `find_canonical_descriptor_in_load_object` is key for ABI-level debugging support.

## `sources/binutils-gdb/gdb/solib-frv.h`
- Purpose: public constructor declaration for FR-V solib support.
- Exposes `make_frv_solib_ops`.
- Depends on `solib.h`.
- Integration role: selected by FR-V target code to install FDPIC-aware shared-library handling.
- Study note: public FR-V FDPIC helpers are not declared here, so they must be declared elsewhere or used via implementation-local knowledge not shown in this prompt.

## `sources/binutils-gdb/gdb/solib-rocm.c`
- Purpose: wraps an existing host `solib_ops` to add ROCm GPU code-object support, including discovery via `amd-dbgapi`, opening code objects from URI-like descriptors, and merging them with host shared libraries.
- Core wrapper is `rocm_solib_ops : solib_ops`, constructed with a host `solib_ops_up`; most methods forward to the wrapped host implementation, while `current_sos`, `create_inferior_hook`, `bfd_open`, `relocate_section_addresses`, and `handle_event` add ROCm behavior.
- Per-inferior state is `solib_info`, holding `solib_list` of `rocm_so` and a `rocm_solib_fd_cache`; the FD cache deduplicates target-side `open`/`close` operations using reference counts.
- Code-object transport is abstracted through BFD iovecs: `rocm_code_object_stream_file` reads a subrange of a target file via `target_fileio_pread`, and `rocm_code_object_stream_memory` snapshots an in-memory ELF image from inferior memory.
- `rocm_bfd_iovec_open` parses URI-style names such as `file://...` or `memory://...`, percent-decodes paths, parses `offset`/`size`, validates inferior PID for memory objects, and returns the appropriate stream object.
- `bfd_open` first defers plain pathnames to the host SVR4 handler; for URI-backed code objects it opens an `elf64-amdgcn` BFD, validates format, checks HSA OSABI/version, and ensures the AMDGPU machine type is supported by both BFD and `amd-dbgapi`.
- `rocm_update_solib_list` asks `amd_dbgapi_process_code_object_list` for device code objects, queries each object’s load address and URI, synthesizes a unique name per code object handle, and stores `lm_info_svr4` with `l_addr`.
- Observer integration is important: `inferior_created` and `inferior_execd` observers replace the program space’s solib ops with the ROCm wrapper once `amd-dbgapi` has attached; `handle_event` also forwards host events and then refreshes ROCm code objects.
- Integration role: this code does not replace host solib logic; it composes with it, appending ROCm device-side objects to the normal host-side solib list.
- Risks: URI parsing is permissive but custom, so malformed descriptors can fail late; support depends jointly on target file I/O, `amd-dbgapi`, AMDGPU BFD knowledge, and correct host/device process association.
- Study notes: the architectural pattern matters here more than the mechanics: ROCm support is an overlay on top of existing solib handling, not a standalone solib backend.

## `sources/binutils-gdb/gdb/solib-svr4-linux.c`
- Purpose: Linux-specific SVR4 shared-library ABI glue supplying `link_map_offsets` layouts for ILP32 and LP64 runtimes.
- Defines two concrete classes, `linux_ilp32_svr4_solib_ops` and `linux_lp64_svr4_solib_ops`, both derived from `svr4_solib_ops`.
- `fetch_link_map_offsets` for each class initializes a static `link_map_offsets` singleton describing `r_debug` and `link_map` field offsets/sizes in the target ABI.
- ILP32 layout uses 4-byte fields and a 20-byte `link_map_size`; LP64 layout uses 8-byte pointer fields and a 40-byte `link_map_size`.
- Factories `make_linux_ilp32_svr4_solib_ops` and `make_linux_lp64_svr4_solib_ops` provide construction entry points.
- Integration role: generic SVR4 solib code depends on these offsets to read runtime linker structures correctly from target memory.
- Risks: the offsets are hard-coded ABI assumptions; if a Linux runtime linker deviates, solib discovery fails at a very low level.
- Study note: this file is small but ABI-critical, because incorrect offsets silently poison all higher-level solib operations.

## `sources/binutils-gdb/gdb/solib-svr4-linux.h`
- Purpose: declarations for Linux SVR4 solib subclasses and their factory functions.
- Defines `linux_ilp32_svr4_solib_ops` and `linux_lp64_svr4_solib_ops`, each overriding `fetch_link_map_offsets`.
- Exposes `make_linux_ilp32_svr4_solib_ops` and `make_linux_lp64_svr4_solib_ops`.
- Depends on `solib-svr4.h`, so it is a Linux-specific specialization layer on top of generic SVR4 support.
- Study note: the header makes the design explicit: Linux behavior differs from generic SVR4 mainly by target ABI field layout, not by replacing the overall solib algorithm.
