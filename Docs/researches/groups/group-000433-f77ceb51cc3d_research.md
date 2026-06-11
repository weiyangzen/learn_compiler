## `sources/binutils-gdb/gold/ffsll.c`
- Purpose: local fallback implementation of `ffsll(long long)` for hosts lacking libc support; returns 1-based index of the least-significant set bit, or `0` for input `0`.
- Important symbols/configuration: guarded only by build selection outside this file; comment notes GCC may replace `ffsll` with a builtin on supported systems.
- Dependencies: `config.h`, `<string.h>` is included but not used in visible code; exports `extern int ffsll(long long)`.
- Integration role: portability shim for gold/host toolchain support, likely linked only when configure decides libc does not provide `ffsll`.
- Risks: correctness depends on build system avoiding duplicate definitions when system `ffsll` exists; linear bit-scan loop is simple but slower than builtin/CPU instruction paths.
- Study notes: cast to `unsigned long long` avoids sign-propagation issues while shifting signed values.

## `sources/binutils-gdb/gold/fileread.cc`
- Purpose: core file I/O layer for gold. It opens inputs, manages cached/mmapped views, supports aligned subviews for archive members, batched reads via `readv`, dependency-file emission, and `Input_file` search/open logic.
- Important symbols/configuration: `HAVE_MMAP`, `HAVE_READV`, `HAVE_STAT_ST_MTIM`; runtime options `map_whole_files()`, `keep_files_mapped()`, `stats()`, `threads()`, `is_static()`, `format_enum()`. Static counters track mapped-byte stats and `files_read`.
- Key classes/functions: `get_mtime`, `File_read::open/reopen_descriptor/release/lock/unlock`, `find_view`, `make_view`, `find_or_make_view`, `read_multiple`, `clear_views`, `write_dependency_file`; `Input_file::find_file/open/open_binary`.
- Dependencies: POSIX I/O (`pread`, `lseek`, `readv`, `mmap`, `stat`), descriptor helpers (`open_descriptor`, `release_descriptor`), threading helpers (`Lock`, `Initialize_lock`, `Hold_optional_lock`), global `parameters`, `Binary_to_elf`, `Dirsearch`, `Task`.
- Integration role: this is the linker’s shared abstraction for reading ELF files, archives, scripts converted to in-memory buffers, and `--format binary` inputs converted into synthetic ELF.
- Risks: view lifetime is subtle; `File_view` destruction requires the underlying `File_read` still be locked. `saved_views_` exists to defer deletion of replaced but still-locked views. Global `files_read` is only lock-protected when stats/options allow initialization. `write_dependency_file` does not check `fopen` failure in visible code.
- Study notes: alignment handling is implemented by prepending zero bytes (`byteshift`) so consumers can treat archive-member data as naturally aligned without copying entire files unnecessarily.

## `sources/binutils-gdb/gold/fileread.h`
- Purpose: declarations for gold’s file-reading subsystem: timestamp abstraction, `File_read`, persistent `File_view`, and `Input_file`.
- Important symbols/configuration: `Timespec` normalizes host `stat` timestamp differences; `File_read::page_size = 8192`, `max_readv_entries = 128`; `Clear_views_mode` controls cache eviction behavior.
- Key API surface: `File_read::get_view/read/get_lasting_view/read_multiple/release/descriptor/get_mtime`; static stats/dependency helpers; `Input_file::open/find_file/try_extra_search_path/will_search_for`.
- Dependencies: `token.h` for `Task_token`, plus forward declarations for `Task`, `Dirsearch`, `Input_file_argument`, `Position_dependent_options`.
- Integration role: defines the ownership and locking contract used throughout gold when tasks read input bytes and when archive/object lifetimes span multiple task phases.
- Risks: `View::Data_ownership` comment says allocated data should use `delete[]`, but implementation in `.cc` uses `free`; current code is internally consistent because allocation uses `malloc`, but the comment is misleading and easy to misuse.
- Study notes: `whole_file_view_` is special-cased throughout the implementation and can be permanent (`DATA_NOT_OWNED`) for test/in-memory inputs.

## `sources/binutils-gdb/gold/freebsd.h`
- Purpose: target-selector variant that recognizes both generic and FreeBSD-flavored BFD names and propagates `ELFOSABI_FREEBSD` into the selected target.
- Important symbols/configuration: `Target_selector_freebsd`, constructor args `machine`, `size`, `is_big_endian`, `bfd_name`, `freebsd_bfd_name`, `emulation`.
- Dependencies: `target.h`, `target-select.h`, `elfcpp::ELFOSABI_FREEBSD`, `strcmp`.
- Integration role: allows one gold target family to accept both normal and FreeBSD object naming/ABI variants while producing correct ELF `EI_OSABI`.
- Risks: selection logic is string-name driven for `do_recognize_by_bfd_name`; wrong BFD naming upstream would bypass FreeBSD OSABI tagging.
- Study notes: `do_recognize` also upgrades the output target if any input object advertises FreeBSD OSABI, so mixed inputs can force the FreeBSD output flavor.

## `sources/binutils-gdb/gold/ftruncate.c`
- Purpose: host portability shim providing `ftruncate` through platform-specific fallbacks.
- Important symbols/configuration: compile-time branches on `F_CHSIZE`, `F_FREESP`, `HAVE_CHSIZE`; final fallback sets `errno = EIO` and fails.
- Dependencies: `config.h`, `unistd.h`, `fcntl.h`, optionally `sys/stat.h`, `errno.h`.
- Integration role: lets gold build/work on older System V and Windows-like hosts lacking native POSIX `ftruncate`.
- Risks: `F_FREESP` path depends on undocumented `fcntl` behavior per comment; extension path writes a single byte after `lseek`, which assumes standard sparse/extend semantics. Failure mode is intentionally crude on unsupported hosts.
- Study notes: this is strictly a libc compatibility layer; it does not add linker-specific behavior.

## `sources/binutils-gdb/gold/gc.cc`
- Purpose: implements the reachability walk for section garbage collection.
- Important symbols/configuration: `Garbage_collection::do_transitive_closure`.
- Dependencies: `gc.h` data structures, especially `worklist()`, `referenced_list()`, and `section_reloc_map()`.
- Integration role: after relocation-derived edges are built, this function computes the transitive closure of live sections from the seeded worklist.
- Risks: algorithm assumes all roots were seeded before invocation and that `section_reloc_map` is complete; no cycle issues due to set membership check, but memory use grows with section graph size.
- Study notes: this is an explicit worklist DFS/BFS-style traversal over `Section_id` graph edges; duplicates are filtered only when popped/inserted, not before push in all cases.

## `sources/binutils-gdb/gold/gc.h`
- Purpose: declarations for section garbage collection and shared relocation-processing template logic used by both `--gc-sections` and ICF.
- Important symbols/configuration: `Garbage_collection`, `Sections_reachable`, `Section_ref`, `Cident_section_map`, `Symbols_data`, `gc_process_relocs`, `get_embedded_addend_size`.
- Dependencies: `elfcpp.h`, `symtab.h`, `object.h`, `icf.h`, global `parameters`, target hooks `gc_add_reference`, scan policy methods on template parameter `Scan`.
- Integration role: `Garbage_collection` stores the section reference graph and section-name aliases for `__start_/__stop_`; `gc_process_relocs` is the core generic walker that interprets relocations, feeds GC edges, and simultaneously records ICF metadata.
- Risks: template logic is dense and multiplexes GC, ICF, function-pointer safety, local/global symbol handling, and C-identifier section retention; this is a high-regression area. `cident_section_name` is reused per relocation iteration and only affects later GC insertion when a matching start/stop symbol is referenced.
- Study notes: local relocations mark section references directly from local symbol section indices; global relocations may resolve through forwarders and only contribute GC edges when the symbol ultimately maps to a non-dynamic ordinary section.

## `sources/binutils-gdb/gold/gdb-index.cc`
- Purpose: builds the `.gdb_index` output section for fast GDB debug-name lookup by scanning DWARF info and optional pubnames/pubtypes tables.
- Important symbols/configuration: `gdb_index_version = 7`; fixed on-disk record sizes; `Gdb_hashtab<T>` open-addressing table; `mapped_index_string_hash`; `Gdb_index_info_reader`; `Gdb_index`.
- Dependencies: DWARF readers/types (`Dwarf_info_reader`, `Dwarf_die`, `Dwarf_range_list`, `Dwarf_pubnames_table`), output layer (`Output_file`, `Output_section_data`), demangler (`cplus_demangle_*`), global `parameters`.
- Integration role: scans `.debug_info`/`.debug_types`, records CU/TU metadata and address ranges, interns names into a string pool, deduplicates symbol entries via hash table, and writes final `.gdb_index` bytes in GDB’s expected layout.
- Risks: manual serialization and offset math are brittle; negative `cu_index_` encodes TUs and is later remapped during writeout. `guess_full_class_name` temporarily advances DWARF relocation state and must reset it correctly. Unsupported languages fall back with warning and early return. `cu_vector_offsets_` is allocated but not freed in visible destructor, suggesting a leak unless ownership is handled elsewhere.
- Study notes: the code strongly prefers `.debug_pubnames`/`.debug_pubtypes` when available for speed, and only falls back to DIE tree traversal when necessary. Declaration tracking exists to reconstruct qualified names through `DW_AT_specification` / `DW_AT_abstract_origin`.

## `sources/binutils-gdb/gold/gdb-index.h`
- Purpose: declarations for `.gdb_index` construction and storage.
- Important symbols/configuration: `Gdb_index` derives from `Output_section_data`; nested records `Comp_unit`, `Type_unit`, `Per_cu_range_list`, `Gdb_symbol`; `Cu_vector`; pubname offset maps.
- Dependencies: `gold.h`, `output.h`, `mapfile.h`, `stringpool.h`, plus forward declarations for DWARF helpers and `Relobj`.
- Integration role: provides the linker-facing API `scan_debug_info`, `add_comp_unit`, `add_type_unit`, `add_address_range_list`, `add_symbol`, and the output hooks `update_data_size`, `do_write`, `do_print_to_mapfile`.
- Risks: ownership is manual for several heap objects (`pubnames_table_`, `pubtypes_table_`, `gdb_symtab_`, `cu_vector_list_`, `cu_vector_offsets_`, `ranges` pointees); correctness depends on destructor completeness and unseen callers.
- Study notes: pubname/pubtype caching is keyed by both object pointer and statement-list offset to avoid rereading equivalent debug tables across related CUs/TUs.

## `sources/binutils-gdb/gold/gold-threads.cc`
- Purpose: runtime-selectable threading substrate for gold, abstracting locks, condition variables, and one-time initialization for threaded and non-threaded builds.
- Important symbols/configuration: `ENABLE_THREADS`; `Lock_impl_nothreads`, `Lock_impl_threads`, `Condvar_impl_nothreads`, `Condvar_impl_threads`, `Once`, `Initialize_lock`; optional fast path with `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_4`.
- Dependencies: `pthread` APIs when enabled; global `parameters->options().threads()` decides runtime behavior; error reporting via `gold_fatal`.
- Integration role: lets the same codebase operate either single-threaded or multi-threaded without littering the linker with direct pthread conditionals.
- Risks: `Once::run_once` uses global `once_pointer`/`once_arg` plus a mutex because `pthread_once` cannot take parameters; correctness depends on strict serialization. Non-threaded lock/condvar implementations assert usage rather than emulate blocking semantics. There is a typo in an error string (`pthead_mutexattr_init`).
- Study notes: `Initialize_lock::initialize()` defers actual lock allocation until options are parsed, because the concrete lock implementation depends on `--threads`.

## `sources/binutils-gdb/gold/gold-threads.h`
- Purpose: public interface for gold’s threading primitives and deferred one-time initialization.
- Important symbols/configuration: `Lock`, `Hold_lock`, `Hold_optional_lock`, `Condvar`, abstract `Once`, concrete `Initialize_lock`.
- Dependencies: compile-time thread feature macros affect private fields in `Once`; otherwise this header is mostly self-contained.
- Integration role: used throughout gold for lightweight synchronization and for “optional lock” patterns where code can run before options make real locking available.
- Risks: API contracts are strict but mostly assertion-based; misuse in non-thread mode may not block, only assert internally. `Condvar` is permanently bound to a specific `Lock`.
- Study notes: `Hold_optional_lock` is important in early-startup/shared-stat code paths that cannot assume locks exist yet.

## `sources/binutils-gdb/gold/gold.cc`
- Purpose: top-level linker orchestration. Handles exit paths, OOM/unreachable helpers, and most importantly the scheduling of initial, middle, GC-specific, and final workqueue tasks.
- Important symbols/configuration: `gold_exit`, `gold_nomem`, `do_gold_unreachable`, helper runners `Middle_runner` and `Gc_runner`, `queue_initial_tasks`, `queue_middle_gc_tasks`, `queue_middle_tasks`, `queue_final_tasks`, `process_incremental_input`.
- Dependencies: nearly every major subsystem: options, target selection, workqueue/tasks, directory search, symbol reading, layout, reloc handling, plugins, GC, ICF, incremental linking, timers.
- Integration role: this is the execution plan for gold. It determines task ordering, blocker/token dependencies, incremental-link behavior, plugin hooks, GC/ICF preprocessing, section layout, relocation scanning, output writing, and final close/build-id steps.
- Risks: very high coordination complexity. Correctness depends on blocker counts matching queued tasks, especially across GC/ICF and postprocessing branches. Incremental paths synthesize or reuse objects based on change detection; bugs here can preserve stale layout/state. Many fatal configuration incompatibilities are enforced here (`-r` with GC/ICF, `-static` with dynobjs, non-ELF dynamic outputs, split-stack mixing).
- Study notes: task scheduling is phase-based rather than fully free-form; GC moves relocation reading earlier so live-section closure can happen before final layout, while ICF runs after GC to avoid folding dead sections.

## `sources/binutils-gdb/gold/gold.h`
- Purpose: central common header for gold-wide basic types, error/reporting APIs, assertions, task-queue entry points, and a few utility helpers.
- Important symbols/configuration: `Exit_status`, `section_size_type`, `section_offset_type`, `gold_*` reporting functions, `gold_unreachable`, `gold_assert`, `convert_types`, `queue_*_tasks`, `cident_section_start_prefix`, `cident_section_stop_prefix`, `is_cident`, `string_hash`, `is_wildcard_string`.
- Dependencies: `config.h`, `ansidecl.h`, `system.h`, system integer/types headers.
- Integration role: nearly every gold source file depends on this header for shared definitions and process-wide interfaces.
- Risks: `gold_assert` is always active and routes to fatal internal-error handling rather than being compiled out. Prefix/hash helpers are simple and pervasive, so subtle behavior changes here would have wide fallout.
- Study notes: `string_hash` intentionally uses the GNU hash-style multiplier for speed; `convert_types` uses a round-trip assertion to catch silent narrowing.
