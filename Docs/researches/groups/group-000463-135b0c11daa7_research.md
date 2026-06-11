## `sources/binutils-gdb/gprofng/libcollector/unwind.c`
- Purpose: low-level stack unwinding for gprofng’s collector, with separate implementations for `SPARC`, `Intel`, `Aarch64`, and `RISCV`. It captures native stacks, optionally Java stacks, OpenMP/MPI stacks, and emits deduplicated frame packets.
- Important symbols/config:
  - `FILL_CONTEXT`, `GET_PC/GET_SP/GET_FP`: architecture-specific register extraction and synthetic context capture.
  - `__collector_ext_unwind_init`, `__collector_get_frame_info`, `__collector_getStackTrace`, `__collector_ext_return_address`: main external entry points.
  - `UIDTable`, `compute_uid()`, `__collector_getUID()`: packet deduplication/compression via rolling hashes and a large shared cache.
  - Env vars `GPROFNG_MAX_CALL_STACK_DEPTH` and `GPROFNG_JAVA_MAX_CALL_STACK_DEPTH` clamp native/Java frame depth.
- Dependencies/integration:
  - Tied to collector runtime APIs from `collector.h`, `collector_module.h`, `gp-experiment.h`, `tsd.h`, `memmgr.h`, and packet layouts in `data_pckts.h`.
  - Uses `dlsym()` to discover JVM/OpenMP support hooks and SPARC helper symbols at runtime.
  - Intel path depends on binutils disassembler support (`opcodes/disassemble.h`, `print_insn_i386`) to parse AVX/VEX/EVEX instructions.
- Integration role: this is the collector-side producer of `Frame_packet`/`Uid_packet` data that later powers stack aggregation and symbolization in the analyzer.
- Risks:
  - Multiple global caches (`UIDTable`, Intel/OpenMP caches) are intentionally racy; comments call some races benign, but correctness depends on that assumption.
  - Intel unwind is a handwritten instruction walker with many architecture/JIT special cases; maintenance risk is high whenever new instruction forms or compiler/JVM codegen patterns appear.
  - Visible SPARC `stack_unwind()` body contains duplicated local declarations/initialization blocks; if this reflects the real file, it would be a compile-time defect.
  - Heavy reliance on raw stack memory, signal/ucontext layouts, and ad hoc return-address adjustment makes portability fragile.
- Study notes: follow the control path `__collector_get_frame_info()` -> `stack_unwind()` -> `compute_uid()`, then compare the simple AArch64 unwinder against the much more complex Intel path to understand where architecture cost comes from.

## `sources/binutils-gdb/gprofng/src/ABS.h`
- Purpose: defines ABS (“Apropos Backtracking Scheme”) status/error codes and helper macros for marking/decoding hardware-counter-derived effective addresses and invalid samples.
- Important symbols/config:
  - `ABS_code` enum: runtime failures (`ABS_BLOCKED`, `ABS_REG_LOSS`, `ABS_INVALID_EA`) and post-processing failures (`ABS_NO_CTI_INFO`, `ABS_INFO_FAILED`, `ABS_CTI_TARGET`).
  - `HWCVAL_ERR_FLAG` and related macros: high-bit tagging for invalid HWC overflow values.
  - `ABS_GET_RT_CODE` / `ABS_GET_PP_CODE`: decode packed status from low bits of an address-like value.
- Dependencies/integration:
  - Declares external string tables `ABS_RT_CODES` and `ABS_PP_CODES`; definitions live elsewhere.
  - Used by profiling/backtracking code that stores failure metadata inside `Vaddr`-like fields.
- Integration role: shared ABI-like contract between collector/analyzer code for representing why an effective-address backtrack succeeded or failed.
- Risks:
  - Encoding status inside address bits assumes consumers never confuse real addresses with reserved `ABS_CODE_RANGE`.
  - `ABS_GET_PP_CODE(EA)` divides by `0xF`, which is unusual and easy to misuse if callers expect a plain nibble shift.
- Study notes: read this alongside HWC event adjustment/validation logic, especially code that rewrites event addresses on failure.

## `sources/binutils-gdb/gprofng/src/Application.cc`
- Purpose: base executable bootstrap for gprofng-side C++ tools: resolves executable path, determines run directory, initializes locale/settings, manages comments, and prints version info.
- Important symbols/config:
  - Global `Application *theApplication`.
  - `set_run_dir()`: resolves install directory, including a symlink workaround when the install path contains spaces.
  - `get_realpath()`: falls back to `PATH` search if `realpath()` on argv[0] fails.
  - Debug-only env var `SP_USE_WORKER_THREADS=no` disables background worker usage.
- Dependencies/integration:
  - Uses `Settings`, `Emsgqueue`, i18n helpers, and filesystem/path helpers from `util.h`.
  - Relies on `VERSION` from build config.
- Integration role: common startup layer inherited by concrete CLI/GUI applications; also centralizes progress callback plumbing.
- Risks:
  - `theApplication` is a writable global singleton.
  - Worker-thread enablement is debug-only and environment-dependent, so behavior can diverge between builds.
  - Temporary symlink creation under `/tmp/.gprofngLinks` adds filesystem state and failure paths.
- Study notes: pair with `Application.h`; constructor/destructor ownership is straightforward and shows what every derived tool gets “for free”.

## `sources/binutils-gdb/gprofng/src/Application.h`
- Purpose: declares the base `Application` class for gprofng executables.
- Important symbols/config:
  - Public lifecycle/API: constructor/destructor, `get_realpath()`, `set_progress()`, comment queue methods, worker-thread query.
  - Protected extension points: pure virtual `usage()`, overridable `check_args()`, `read_rc()`, `set_progress_func()`.
  - State: program identity/path fields, settings pointer, comment queue, licensing flags, worker-thread count.
- Dependencies/integration:
  - Forward-declares `Settings`, `Emsg`, `Emsgqueue`; includes only `dbe_types.h`.
  - Exposes global `theApplication`.
- Integration role: the shared superclass shaping command-line parsing and initialization across analyzer-side binaries.
- Risks:
  - Raw owning pointers and `char*` fields require disciplined manual memory management.
  - `print_version_info()` is an instance method, not static, so callers need a constructed object context.
- Study notes: note the split between common behavior here and application-specific behavior in derived classes not shown.

## `sources/binutils-gdb/gprofng/src/ArchiveExp.cc`
- Purpose: specialized `Experiment` subclass logic for reading archived experiments and linking load objects into founder archives.
- Important symbols/config:
  - Constructor initializes archive flags, locates experiment directory, and loads log metadata.
  - `read_data(int s_option)`: reads archives/map/java classes and, for “used only” modes, resolves frame info and marks referenced functions/modules/load objects/source files as used.
  - `createLinkToFndrArchive()`: creates symlinks from per-experiment archive entries to founder-level archive content keyed by checksum.
- Dependencies/integration:
  - Uses `Experiment` APIs such as `read_archives()`, `read_map_file()`, `read_frameinfo_file()`, `callTree()`.
  - Traverses `CallStack`, `LoadObject`, `Function`, `Module`, `DbeFile`, and data descriptors.
- Integration role: archive import path that minimizes copied data and supports pruning to only used binaries/sources.
- Risks:
  - Symlink creation and directory creation are error-prone filesystem operations with stderr-only reporting.
  - “Used object” marking depends on fully realized call-stack and histable relationships; partial/malformed experiment data can under-mark content.
- Study notes: the “used only” path is important for understanding how archive slimming is driven from resolved call stacks rather than raw file lists.

## `sources/binutils-gdb/gprofng/src/ArchiveExp.h`
- Purpose: declares `ArchiveExp`, a thin `Experiment` subclass for archived experiment handling.
- Important symbols/config:
  - Public methods: constructor, destructor, `createLinkToFndrArchive()`, `read_data()`.
  - Private flags: `force_flag`, `copyso_flag`, `use_fndr_archives`.
- Dependencies/integration:
  - Includes `Experiment.h`; forward-declares `LoadObject`.
- Integration role: interface boundary for archive-specific experiment operations.
- Risks:
  - Flag semantics are opaque here; behavior is defined almost entirely in implementation and inherited base class code.
- Study notes: most real behavior is in `ArchiveExp.cc`; header mainly documents that archive handling is a specialization, not a separate subsystem.

## `sources/binutils-gdb/gprofng/src/BaseMetric.cc`
- Purpose: implements metric definitions and derived-metric evaluation for analyzer-side profiling views.
- Important symbols/config:
  - `BaseMetric::init()` sets common defaults; `specify()` maps each `Type` to packet kind, expressions, units, precision, and user-visible names.
  - Constructors cover built-in metrics, hardware counters, and derived metrics.
  - `set_cond_spec()`, `set_val_spec()`, `set_expr_spec()` parse expressions through `dbeSession->ql_parse()`.
  - `Definition` implements a tiny expression tree for derived metrics, currently only primitive or divide.
- Dependencies/integration:
  - Pulls constants/types from session, expression parser, HWC definitions, and packet enums.
  - Uses many event-field names in strings (`MSTATE`, `EVT_TIME`, `HWCINT`, `OMPSTATE`, etc.), so it is tightly coupled to the query language and packet schema.
- Integration role: central registry of built-in metric semantics used by views, comparisons, and packet aggregation.
- Risks:
  - `last_id` is global static and not thread-safe.
  - Invalid metric expressions in `set_cond_spec()` / `set_val_spec()` call `abort()`, so malformed config is fatal.
  - Derived-metric parser only handles slash-separated division; unsupported forms silently return `NULL`.
  - Some boolean expressions rely on operator precedence in formatted strings, which is easy to misread.
- Study notes: start with `specify()` because it defines nearly all built-in metric behavior in one switch; then inspect `Definition::add_definition()` for the limited derived-metric grammar.

## `sources/binutils-gdb/gprofng/src/BaseMetric.h`
- Purpose: declares the `BaseMetric` abstraction and the `Definition` tree used for derived metrics.
- Important symbols/config:
  - `BaseMetric::Type` and `SubType` enums are explicitly synced with `AnMetric.java`.
  - Accessors expose packet type, value style, precision, expressions, and HWC linkage.
  - `Definition` supports `opPrimitive` and `opDivide`.
  - Precision macros `METRIC_SIG_PRECISION` and `METRIC_HR_PRECISION` both map to `MICROSEC`.
- Dependencies/integration:
  - Includes `dbe_structs.h`, `hwcentry.h`, and `Table.h`.
  - Uses forward declarations for `Expression`, `Definition`, `Histable`, and `Vector`.
- Integration role: shared metric metadata model across report/view code.
- Risks:
  - Header itself documents `last_id` as not MT-safe.
  - Enum ordering is part of an external contract with Java code, so additions/reorders are ABI/API-sensitive.
- Study notes: this header is the schema for what a metric means: source packets, value type, visibility, and optional comparison/derived behavior.

## `sources/binutils-gdb/gprofng/src/BaseMetricTreeNode.cc`
- Purpose: builds and maintains a tree of metric categories and registered concrete metrics for UI/report organization.
- Important symbols/config:
  - `build_basic_tree()` creates root categories for duration, heap, clock, HWC, sync, OMP, I/O, static, and “other”.
  - `register_metric()` either binds a metric to an existing logical node or creates a new child under an inferred category.
  - `get_nearest_registered_descendents()` / `get_all_registered_descendents()` traverse only registered/live branches.
- Dependencies/integration:
  - Uses `BaseMetric`, HWC descriptions, `Experiment`/`Metric` naming helpers, and `Vector`.
  - Category names/macros come from `BaseMetricTreeNode.h`.
- Integration role: presentation/navigation structure on top of `BaseMetric`; it groups metrics by profiling domain and composite relationships.
- Risks:
  - Classification is hard-coded in a large switch; new metric types require coordinated updates here.
  - Uses `assert(found != NULL)` after category inference, so tree/category drift becomes a hard failure in debug builds.
- Study notes: `register_metric()` is the key function because it encodes how raw metrics appear under user-facing categories.

## `sources/binutils-gdb/gprofng/src/BaseMetricTreeNode.h`
- Purpose: declares tree nodes used to organize metrics into named/unit-bearing categories.
- Important symbols/config:
  - String macros for unit names and synthetic category node IDs like `L1_DURATION`, `L2_HWC_GENERAL`, `L1_OTHER`, `L1_STATIC`.
  - Node state includes `registered`, `num_registered_descendents`, `isCompositeMetric`, and optional attached `BaseMetric*`.
- Dependencies/integration:
  - Includes `BaseMetric.h`; relies on `Vector<BaseMetricTreeNode*>`.
- Integration role: metadata wrapper for metric browsing and grouping rather than metric computation.
- Risks:
  - Node identity uses raw strings (`name`), so category renames affect lookup behavior.
- Study notes: keep the distinction clear between category-only nodes and nodes backed by a concrete `BaseMetric`.

## `sources/binutils-gdb/gprofng/src/CacheMap.h`
- Purpose: simple high-speed, lossy hash map template for pointer/integer-like keys and values.
- Important symbols/config:
  - Assumptions are explicit: only equality lookup, external ownership of keys/values, `(Key_t)0` and `(Value_t)0` are invalid.
  - Uses chunked growth from `INIT_SIZE` (`1<<14`) up to `MAX_SIZE` (`1<<20`).
  - `put()`, `get()`, `remove()` all map through a single hashed entry slot; there is no collision chain.
- Dependencies/integration:
  - Inherits `Map<Key_t, Value_t>` and only supports `REL_EQ`.
  - Includes `vec.h` and `Map.h`, though logic is self-contained.
- Integration role: fast cache where occasional overwrites/misses are acceptable, e.g. call-stack hash memoization.
- Risks:
  - Not a general-purpose map: collisions overwrite prior entries, `remove()` does not clear `key`, and there is no load-factor management beyond chunk expansion.
  - `hash()` assumes `Key_t` is shift/xor-friendly; non-integral keys would be unsafe.
- Study notes: this is effectively a direct-mapped cache with resizing, not a correctness-preserving associative container.

## `sources/binutils-gdb/gprofng/src/CallStack.cc`
- Purpose: constructs canonicalized call-stack DAG nodes from resolved frame packets, including native, Java, and OpenMP user/expert stacks.
- Important symbols/config:
  - `Descendants` maintains sorted child arrays with small-buffer optimization.
  - `CallStackP` is the concrete implementation behind `CallStack::getInstance()`.
  - `add_stack()` canonicalizes a `Vector<Histable*>` into shared `CallStackNode`s, memoized by `CacheMap<uint64_t, CallStackNode*>`.
  - `add_stack_java()` / `add_stack_java_epilogue()` merge Java frames with matching JNI/native frames and set `PROP_USTACK`/`PROP_XSTACK`/`PROP_JTHREAD`.
  - `adjustEvent()` applies ABS/HWC correction logic to leaf PCs and event addresses.
- Dependencies/integration:
  - Deeply tied to `Experiment`, `DataDescriptor`, `FramePacket`, `DbeInstr`, `Function`, `Module`, `LoadObject`, `DbeSession`, and numerous `PROP_*` fields.
  - Uses `CacheMap` for fast stack reuse and `DbeLock` for coarse synchronization during node insertion.
- Integration role: analyzer-side consumer of collector frame packets; it transforms raw stacks into reusable graph structures that reports and archive pruning later walk.
- Risks:
  - Global debug counters (`total_calls_add_stack`, etc.) and stack cache behavior are not obviously thread-safe beyond node creation locking.
  - Stack hashing uses pointer values and size; collisions are checked structurally, but cache replacement is lossy because `CacheMap` itself is lossy.
  - OpenMP/JNI handling is full of special cases and state transitions, so regressions are likely when collector formats change.
- Study notes: read in this order: canonical stack insertion (`add_stack(Vector<...>)`), native frame-packet translation (`add_stack(DataDescriptor,...)`), then Java/OpenMP augmentation.

## `sources/binutils-gdb/gprofng/src/CallStack.h`
- Purpose: declares call-stack node/container types and the abstract `CallStack` interface.
- Important symbols/config:
  - `Descendants`: sorted child list with `find/append/insert`.
  - `CallStackNode`: stack DAG node holding `instr`, `ancestor`, and optional `alt_node` for hidden-stack views.
  - `CallStack` static helpers: `stackSize`, `getStackPC`, `getStackPCs`, `setHideStack`, `compare`.
- Dependencies/integration:
  - Includes `Experiment.h`, `DbeLock.h`, and `dbe_structs.h`; forward-declares major analysis objects.
- Integration role: public abstraction used by experiment/view code to store and inspect canonical call stacks without exposing the concrete implementation.
- Risks:
  - Uses raw `void*` for opaque stack handles, so type safety depends entirely on disciplined internal use.
- Study notes: `compare()` orders stacks by `instr->id`, not address, to keep ordering stable across platforms.

## `sources/binutils-gdb/gprofng/src/CatchOutOfMemory.cc`
- Purpose: installs a process-wide `new` failure handler and wraps `real_main` to exit cleanly on allocation failure.
- Important symbols/config:
  - `out_of_mem()` prints a simple error and exits with status `2`.
  - `catch_out_of_memory()` sets `std::set_new_handler(out_of_mem)`, catches `std::bad_alloc`, then deletes global `theDbeApplication`.
- Dependencies/integration:
  - Depends on `DbeApplication.h` and a global application object managed elsewhere.
- Integration role: top-level crash containment for analyzer executables, ensuring OOM becomes a deterministic exit code.
- Risks:
  - `name` is a global mutable pointer to `argv[0]`.
  - The handler exits immediately rather than unwinding, so normal cleanup is skipped on OOM.
- Study notes: this is intentionally minimal; it treats OOM as unrecoverable process failure rather than a reportable exception.
