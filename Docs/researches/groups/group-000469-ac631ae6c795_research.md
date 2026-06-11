## `sources/binutils-gdb/gprofng/src/FileData.h`
- Purpose: `Histable` subtype for per-file, per-virtual-FD, or per-I/O-callstack aggregation. Stores cumulative read/write/other/error timings, byte counts, descriptor metadata, and size-bucket statistics.
- Important symbols: virtual FD constants (`VIRTUAL_FD_*`), display names (`<stdin>`, `<stdout>`, `<Total>`), filesystem type buffer `fsType[FSTYPESZ]`, and byte bucket thresholds from `_1KB` through `_10TB`.
- Key API: `addReadEvent`, `addWriteEvent`, `addOtherEvent`, `addErrorEvent`; setters for descriptor lists and virtual FD lists; `setReadStat`/`setWriteStat` for distribution stats; `get_type()` and `get_addr()` identify the object to histogram infrastructure.
- Dependencies: `Histable`, `Vector`, `gp-time.h` `hrtime_t`, and `data_pckts.h` enums like `FileSystem_type`.
- Integration role: backing record for `IOActivity`, and special-cased by `Hist_data::sort_compare` for name/index sorting.
- Risks/study notes: ownership is raw-pointer-heavy (`char*`, `Vector*`); implementation of `init`, copy constructor, and stat-bucket methods is elsewhere and determines reset/copy semantics.

## `sources/binutils-gdb/gprofng/src/Filter.cc`
- Purpose: implements numeric selection filters parsed from strings like `1-5,7,9`, used for samples/threads/LWPs/CPUs.
- Core behavior:
  - `update_range()` derives valid ranges from `Experiment` state (`nsamples`, `min_thread`, `max_cpu`, etc.).
  - `set_pattern()` parses `all`, `none`, and comma/range syntax, builds normalized `RangePair` vectors, clips to known bounds, and preserves the old filter on parse failure.
  - `get_advanced_filter()` emits boolean expressions such as `(THRID>=1 && THRID<=4)`, likely for the expression engine.
- Important algorithms: `include_range()` merges overlapping/adjacent intervals in sorted order; `is_selected()` is linear over ranges; `get_next_number()` uses `strtoll`.
- Dependencies: `Experiment`, `StringBuilder`, `util` allocation/string helpers, `Vector`, i18n macros (`GTXT`, `NTXT`).
- Risks: parser only treats `EINVAL` as conversion failure, not overflow; `status` text for selected subsets still prints total/range rather than selection coverage when range is known; manual memory ownership is pervasive.

## `sources/binutils-gdb/gprofng/src/Filter.h`
- Purpose: declares `FilterNumeric`, a reusable numeric-range filter object.
- Important fields: `items` as sorted `RangePair*` list, `first/last` bounds, `nselected/nitems`, `cmd`/`name` display metadata, and public `prop_name` used by advanced filter generation.
- Public API: range setup, pattern/status retrieval, pattern parsing, membership test, and accessors for filter command/name/count.
- Dependencies: forward-declared `Experiment`; uses `Vector` and `data_pckts.h` integer types.
- Integration role: instantiated by `FilterSet` for built-in dimensions such as sample/thread/LWP/cpu/gcevent.
- Study notes: `items == NULL` means “all”; empty `Vector` means “none”. That sentinel distinction is critical to downstream logic.

## `sources/binutils-gdb/gprofng/src/FilterExp.h`
- Purpose: thin wrapper binding an `Expression` to an `Expression::Context` plus a `noParFilter` flag.
- Important API: `passes()` delegates to `expr->passes(ctx)` with null-expression treated as pass-all; `put()` updates context from a `DataView` and event id.
- Dependencies: `Expression` and its nested `Context`, plus `DataView`.
- Integration role: likely a per-filter execution unit for event filtering without duplicating context setup.
- Risks/study notes: destructor deletes only `ctx`, not `expr`; ownership is intentionally asymmetric and callers must manage expression lifetime.

## `sources/binutils-gdb/gprofng/src/FilterSet.cc`
- Purpose: constructs and combines the default numeric filters for a `DbeView`/`Experiment`.
- Important configuration: manifest order of filters is sample, thread, LWP, cpu, gcevent; each gets a specific `prop_name` (`SAMPLE_MAP`, `THRID`, `LWPID`, `CPUID`, `GCEVENT_MAP`) used in advanced expressions.
- `get_advanced_filter()` ANDs together non-null per-filter expressions, short-circuits to `0` if any filter is explicitly empty, and returns `NULL` when enabled filters impose no restriction.
- Dependencies: `FilterNumeric`, `StringBuilder`, `Experiment`, i18n.
- Integration role: bridge from UI/stateful filter objects to a single boolean expression string.
- Risks/study notes: `gcevent` is appended but there is no manifest constant for its index in `FilterSet.h`; consumers using hard-coded indices must stay aligned manually.

## `sources/binutils-gdb/gprofng/src/FilterSet.h`
- Purpose: declaration for the container managing all numeric filters plus a single enable/disable switch.
- Important symbols: index macros for sample/thread/LWP/cpu filters (`*_FILTER_IDX`), `get_advanced_filter()`, `get_filter(int)`, `get_all_filters()`.
- Dependencies: `Vector`, `dbe_types.h`, forward declarations for `DbeView`, `Experiment`, `FilterNumeric`.
- Integration role: small state object attached to a view.
- Study notes: only four index macros are defined even though `FilterSet.cc` builds five filters.

## `sources/binutils-gdb/gprofng/src/Function.cc`
- Purpose: implements `Function` and `JMethod`, central program-code objects representing native or Java methods, instruction lookup, source mapping, and derived-function naming.
- Important behavior:
  - Name handling: `set_name()` stores mangled/match/comparable forms, strips globalization prefixes, and demangles C++/Java-style names; `get_name()` supports mangled/short/SONAME formats.
  - Addressing: `get_addr()` combines load-object segment index with image offset; `find_dbeinstr()` and `find_previous_addr()` use binary search plus small hash caches.
  - Source mapping: `add_PC_info`, `lookup_PCInfo`, `mapPCtoLine`, `mapLineToPc`, `pushSrcFile`/`popSrcFile`, and `copy_PCInfo` maintain offset-to-line/source relationships.
  - Derived functions: `findDerivedFunctions()` decodes Oracle/OpenMP-style mangled prefixes (`_$d1`, `_$p1`, etc.) into human-readable outline/parallel/task/clone names and links back to the user function.
  - Cross-experiment comparison: `get_comparable_objs()` matches functions by `comparable_name` across comparable modules/load objects.
- Java-specific logic: `translate_method_field`/`translate_method` decode JVM signatures into readable method names; `jni_match()` heuristically matches Java methods to native `Java_...` JNI implementations.
- Dependencies: `Module`, `LoadObject`, `SourceFile`, `DbeLine`, `DbeInstr`, `DbeSession`, demangler, settings/session global state.
- Risks: extensive raw memory/state mutation; several caches depend on `size > 2048`; derived-function decoding assumes specific naming encodings; source-line sizes are incrementally maintained and sensitive to insertion order.

## `sources/binutils-gdb/gprofng/src/Function.h`
- Purpose: declaration of `Function` and Java subclass `JMethod`.
- Important fields:
  - identity/metadata: `flags`, `module`, `line_first/line_last`, `size`, `img_offset`, `img_fname`, `chksum`
  - source/instruction state: `linetab`, `instrs`, `addrs`, `curr_srcfile`, `def_source`, `defaultDbeLine`
  - comparison/aliasing: `alias`, `usrfunc`, `derivedNode`, `comparable_name`
  - inline support: `inlinedSubr`, `inlinedSubrCnt`
- Important constants: function flags (`FUNC_FLAG_PLT`, `FUNC_FLAG_SIMULATED`, `FUNC_NOT_JNI`, etc.), `FUNC_NO_SAVE`, `FUNC_ROOT`, `MAXDBUF`.
- Integration role: `Histable` subtype used throughout symbolization, line/instruction tabs, comparison, and callstack attribution.
- Study notes: `cardinal()` resolves aliases; many operations assume callers have populated module/source data first.

## `sources/binutils-gdb/gprofng/src/HashMap.h`
- Purpose: generic chained hash map with a side `Vector<Value_t>` storing inserted values; includes specializations for `char*`, `uint64_t`, `Histable*`, and `MemObj*`.
- Important design points:
  - key helpers are specialized free templates: `get_hash_code`, `is_equals`, `copy_key`, `delete_key`.
  - `put()` overwrites first matching key’s value but still appends every value to `vals`.
  - `get(key,val)` is multimap-like: if same key exists, it preserves the first value as canonical and can insert additional values after it.
  - `values(key)` returns all values for a key; `values()` exposes the insertion vector.
- Dependencies: `Vector`, `StringBuilder`, `util`, `Histable`, `MemObject`.
- Integration role: used for file/module/object lookup and some one-to-many mappings.
- Risks: `vals` is not pruned on `remove()`/`clear()` semantics beyond reset; `containsKey()` assumes `Value_t` is pointer-like/null-comparable; `dump()` assumes `Value_t` has `get_name()` and `%p` suitability.

## `sources/binutils-gdb/gprofng/src/HeapActivity.cc`
- Purpose: computes histogram data for heap activity, currently for `HEAPCALLSTACK`.
- Main flow:
  - `compute_metrics()` caches `ALL`-mode results, ensures callstack aggregation exists, materializes `Hist_data`, fills totals, row values, sorts, and computes min/max.
  - `computeCallStack()` scans filtered heap packets (`DATA_HEAPSZ`, `DATA_HEAP`), groups allocation/leak data by stack id, and tracks peak memory usage metadata on the total object.
- Important metrics handled: allocation bytes/count and leak bytes/count.
- Dependencies: `DbeView`, `DbeSession`, `Experiment`, `MetricList`, `Hist_data`, `HeapData`, event property constants (`PROP_HSIZE`, `PROP_HTYPE`, `PROP_HLEAKED`, etc.).
- Integration role: heap-specific producer feeding generic histogram rendering.
- Risks: stateful object with multiple caches; `FREE`/`MUNMAP` update peak-memory metadata using last `hData` in scope if non-null, which is subtle; comment notes a known 2x event-processing cost.

## `sources/binutils-gdb/gprofng/src/HeapActivity.h`
- Purpose: declaration of heap histogram aggregator.
- Important state: vectors for active heap objects and callstack-grouped objects, total object, callstack map, cached `Hist_data` for `ALL`, and owning `DbeView`.
- Public API: constructor, destructor/reset, `compute_metrics`.
- Dependencies: `Hist_data`, `Metric`, `HeapData`, `DefaultMap`, `dbe_types.h`.
- Study notes: only callstack mode is visible here; no file/process breakdown analogous to `IOActivity`.

## `sources/binutils-gdb/gprofng/src/HeapData.cc`
- Purpose: implementation of heap aggregation record.
- Important behavior:
  - `init()` zeroes counts/bytes, resets peak metadata, and initializes allocation/leak size-bucket stats with smallest set to `_10TB`.
  - copy constructor duplicates cumulative counters plus peak stack/timestamp vectors.
  - `setPeakMemUsage()` records all stack ids/timestamps tied for maximum observed heap size.
  - `setAllocStat()` / `setLeakStat()` bucket sizes into fixed ranges from bytes to terabytes.
- Dependencies: `util` allocation helpers, constants from `HeapData.h`.
- Integration role: payload object produced by `HeapActivity` and consumed by `Hist_data`.
- Risks: raw duplication of vectors is manual; bucket thresholds are inclusive upper bounds, so classification policy is embedded here.

## `sources/binutils-gdb/gprofng/src/HeapData.h`
- Purpose: `Histable` subtype for heap-callstack aggregation.
- Important symbols: total-name/id constants, byte bucket constants, getters for alloc/leak totals and per-bucket distributions, peak-memory tracking vectors.
- Key API: `addAllocEvent`, `addLeakEvent`, `setPeakMemUsage`, `setAllocStat`, `setLeakStat`, `get_addr()` returning `stackId`.
- Dependencies: `Histable`, `Vector`, `gp-time.h`, `data_pckts.h`.
- Integration role: heap analogue of `FileData`.
- Study notes: `histType` defaults to `HEAPCALLSTACK`; `id` and `stackId` are distinct and both are used by higher-level code.

## `sources/binutils-gdb/gprofng/src/HeapMap.cc`
- Purpose: custom allocator/map for tracking live heap allocations and `mmap` intervals.
- Two separate mechanisms:
  - address-hash chains (`allocate`/`deallocate`) map exact allocation address to a `long val`.
  - ordered interval list `mmaps` tracks mapped regions and returns `UnmapChunk` lists describing displaced intervals during `mmap`/`munmap`.
- Important implementation details: object pooling via fixed-size `HeapObj` chunks (`HEAPCHUNKSZ`), address hash `(((x)>>6)%HEAPCHAINS)`, reverse-sorted per-bucket chains.
- `process()` handles overlap cases by splitting existing intervals, returning removed/truncated ranges as `UnmapChunk` nodes.
- Dependencies: local structs in `.cc`, `HeapMap.h`.
- Integration role: low-level state tracker for heap/mmap event processing.
- Risks: complex interval surgery with manual freelists; destructor frees `HeapChunk` wrappers but not the `HeapObj[]` memory they point to, unless `delete c` indirectly owns it elsewhere (not visible here). That is a likely leak in this translation unit.

## `sources/binutils-gdb/gprofng/src/HeapMap.h`
- Purpose: declaration of heap allocation/map tracker and returned `UnmapChunk` linked-list node.
- Public API: `allocate`, `deallocate`, `mmap`, `munmap`.
- Private helpers: freelist chunk allocation and unified interval `process`.
- Dependencies: `dbe_types.h`, `vec.h`.
- Study notes: `long val` is opaque payload; semantics depend on caller.

## `sources/binutils-gdb/gprofng/src/Hist_data.cc`
- Purpose: core histogram container and sorting/formatting engine; also includes implementations for `DbeInstr`, `DbeLine`, `DbeEA`, `CStack_data`, and base `Histable`.
- Major responsibilities:
  - `Hist_data`: own `HistItem` rows, totals/min/max/threshold rows, metric metadata, sorting, thresholding, printing, and selection-to-object-id translation.
  - Sorting: `sort_compare_all`/`sort_compare_dlayout` handle alpha/value/aux sorts with special rules for `FileData`, `MemObj`, `IndexObject`, source/disassembly layouts, and function address tie-breaks.
  - Formatting: `print_label`, `print_row`, `get_histmetrics`, delta/ratio rendering via `TValue`.
  - Min/max/threshold computation: per-visible metric, with special handling for callsite-inclusive source/disassembly rows.
- `DbeInstr` highlights:
  - name synthesis includes function+offset, special pseudo-address handling for Java unknown frames, optional inline-chain annotation, and line suffixes.
  - `pc_cmp` defines ordering/overlap semantics for instructions.
- `DbeLine` highlights:
  - generates display names for function/line/source context;
  - `convertto()` resolves back to instruction/function/source file, including ambiguous source-line-to-function cases via `DbeView`/`PathTree`.
- `Histable` highlights: comparison-object cache invalidation keyed by `ExpGroup::phaseCompareIdx`.
- Dependencies: broad integration point across metrics, sessions, path tree, source files, memory/index/file objects, and comparison machinery.
- Risks: very large mixed-responsibility file; many type-specific branches mean adding new `Histable::Type` values requires touching sort/print/convert logic in multiple places.

## `sources/binutils-gdb/gprofng/src/Hist_data.h`
- Purpose: declarations for histogram rows (`HistItem`), histogram container (`Hist_data`), and callstack presentation structure (`CStack_data`).
- Important API:
  - build/query: `append_hist_item`, `find_hist_item`, `fetch`, `size`
  - ordering/statistics: `sort`, `resort`, `compute_minmax`, `set_threshold`, `above_threshold`
  - rendering: `get_value`, `print_row`, `print_content`, `print_label`, `get_histmetrics`
  - selection export: `get_object_indices`
- Important enums: `Mode` (`ALL`, `SELF`, `LAYOUT`, etc.), `Sort_order`, `Sort_type`, `Hist_status`.
- Dependencies: `MetricList`, `Histable`, `HashMap`, `Map`, `DerivedMetrics`.
- Integration role: shared output format for `IOActivity`, `HeapActivity`, path-tree views, source/disassembly, and more.
- Study notes: `viewowned` documents inconsistent ownership conventions across the codebase; that is an explicit maintenance hazard.

## `sources/binutils-gdb/gprofng/src/Histable.h`
- Purpose: base type hierarchy for all histogrammable entities: code objects, data objects, I/O/heap pseudo-objects, and supporting view objects.
- Important pieces:
  - `Histable::Type` includes code/data plus `IOACTFILE`, `IOACTVFD`, `IOCALLSTACK`, `HEAPCALLSTACK`.
  - `NameFormat` controls function/instruction/line naming.
  - Base comparison support via `comparable_objs`, `id`, `get_compare_obj()`, `convertto()`.
- Declares derived lightweight types:
  - `Other`: generic placeholder histable
  - `DbeInstr`: instruction object with function-relative address and inline/source mapping helpers
  - `DbeEA`: effective address wrapper around `DataObject`
  - `DbeLine`: source-line object supporting base/per-function variants
  - `HistableFile`: histable carrying `DbeFile`
- Dependencies: `Expression`, `dbe_structs.h`, messaging, and forward declarations for source/function/data types.
- Integration role: central polymorphic contract used across sorting, conversion between tabs/views, and cross-experiment comparison.
- Risks/study notes: comments document nuanced `DbeLine` subtype semantics that are easy to break if callers assume one-to-one line/function mapping.

## `sources/binutils-gdb/gprofng/src/IOActivity.cc`
- Purpose: computes histogram data for I/O activity grouped by file, virtual FD, or callstack.
- Main flow:
  - `compute_metrics()` selects/caches aggregation mode, creates/fills `Hist_data`, sorts, and computes min/max.
  - `computeData()` scans `DATA_IOTRACE` packets, updates per-FD `FileData` from each experiment’s `fDataMap`, aggregates totals, and optionally folds multiple FDs into per-file objects using `HashMap<char*, FileData*>`.
  - `computeCallStack()` groups I/O by stack id from `getStack(viewMode, ioPkts, i)`.
- Important metrics: read/write bytes/count/time, other count/time, error count/time. Time values are converted from `hrtime_t` to seconds by dividing by `NANOSEC`.
- Dependencies: `DbeView`, `DbeSession`, `Experiment`, `MetricList`, `FileData`, `DefaultMap`, event property enums from `data_pckts.h`.
- Integration role: I/O-specific producer feeding generic histogram UI/export code.
- Risks:
  - `reset()` mutates per-experiment `FileData` objects in-place via `init()`, so callers depend on shared object reuse.
  - file aggregation uses filename string keys; path normalization semantics depend entirely on upstream `FileData`.
  - callstack mode ignores `vFd <= 0`, which excludes some pseudo-descriptors by design.

## `sources/binutils-gdb/gprofng/src/IOActivity.h`
- Purpose: declaration of I/O histogram aggregator.
- Important state: separate vectors for file/vfd/callstack groupings, total object, filename hash, stack/vfd maps, cached `Hist_data` for `ALL`, and owning `DbeView`.
- Public API: constructor, destructor/reset, `compute_metrics`.
- Dependencies: `Hist_data`, `Metric`, `FileData`, `DefaultMap`, `dbe_types.h`.
- Study notes: cache ownership is split; comment says `hist_data_*_all` are deleted by `DbeView`, not by `IOActivity`.

## `sources/binutils-gdb/gprofng/src/IndexMap2D.h`
- Purpose: simple sparse-ish 2D index map implemented as `Vector<Vector<Value_t>*>`.
- Behavior: `put()` auto-expands outer/inner vectors by index; `get()` returns zero/null for out-of-range keys; `remove()` nulls the slot but does not shrink.
- Dependencies: `Map2D`, `Vector`, `assert.h`.
- Integration role: fast direct-index storage where both keys are non-negative integer-like values.
- Risks: assumes `Key1_t`/`Key2_t` are comparable to zero and castable to `int`; no bounds protection against huge sparse indexes causing large vectors.

## `sources/binutils-gdb/gprofng/src/IndexObject.cc`
- Purpose: implements `IndexObject`, a `Histable` wrapper for synthetic index dimensions such as thread, CPU, sample, GC event, process, experiment, byte bucket, and duration bucket.
- Important behavior:
  - `set_name_from_context()` can refine thread/process/experiment names using runtime context, Java thread mapping, and comparison-mode metadata.
  - `get_name()` lazily synthesizes human-readable labels for built-in index types, including bucket labels for bytes and durations.
  - custom index objects (`indextype >= INDEX_LAST`) use definitions from `DbeSession` and may format memory-object-specific values specially.
- Important helpers: packed-id extractors (`extractExpgrid`, `extractExpid`, `extractPayload`); `printCompareLabel()` emits baseline/comparison group prefixes.
- Dependencies: `Expression::Context`, `DbeSession`, `DbeView`, `Experiment`, `StringBuilder`, Java thread APIs.
- Integration role: bridges raw numeric/group ids into labels suitable for histograms and filters.
- Risks: packed-id bit layout is hard-coded; name finalization depends on whether Java thread info was available at formatting time.

## `sources/binutils-gdb/gprofng/src/IndexObject.h`
- Purpose: declaration for `IndexObject` and index-object-type metadata.
- Important symbols:
  - built-in `IndexObjTypes_t`: threads, CPUs, samples, GC events, seconds, processes, experiments, bytes, duration.
  - packed-id bitfield constants (`INDXOBJ_*_SHIFT/MASK`) for experiment/thread composite ids.
  - `IndexObjType_t`, which stores user-defined/custom index-space metadata and expression objects.
- Dependencies: `Histable`, `Expression`.
- Integration role: used by indexing/grouping features and machine-model-defined index objects.
- Study notes: `requires_string_sort()` flags cases where alpha sort should use generated text instead of numeric index ordering.

## `sources/binutils-gdb/gprofng/src/IntervalMap.h`
- Purpose: ordered interval-like map implemented as a sorted array of `Entry*` backed by chunked storage.
- Behavior:
  - `put()` binary-searches by exact key, replacing duplicates or inserting new entries in sorted order.
  - `get(key, rel)` supports relational lookups (`LT`, `LE`, `EQ`, `GE`, `GT`) by returning nearest neighbor values.
  - storage grows in `CHUNK_SIZE` blocks of 16384 entries.
- Dependencies: `Map`, `Vector`.
- Integration role: generic ordered lookup structure where predecessor/successor queries matter.
- Risks:
  - `put()` uses `delete chunks;` after allocating `Entry** new_chunks`; for array ownership this should likely be `delete[]`.
  - `remove()` is unimplemented and asserts.
  - despite the name, only keys are ordered; interval semantics come from nearest-neighbor lookup rather than explicit `[start,end)` ranges.

## `sources/binutils-gdb/gprofng/src/LoadObject.cc`
- Purpose: implements `LoadObject`, the core binary/load-module container responsible for ELF/debug-info access, function lookup, symbol post-processing, and cross-experiment comparison.
- Important behavior:
  - creation/setup: `create_item`, constructor, `set_name`, path/runtime-path/checksum handling.
  - binary/debug loading: `get_elf()`, `openDebugInfo()`, `read_stabs()`, `sync_read_stabs()`; supports ELF, GNU debug files, archive-contained objects, and Java class-file fallback.
  - symbol organization: `functions`, per-load-object/module collections, hash tables for fast `find_function()`/`find_dbeinstr()`.
  - post-processing: sorts functions, resolves aliases for same-address symbols (`fixFuncAlias`), and runs `Function::findDerivedFunctions()`.
  - gap filling: `find_function(uint64_t)` synthesizes `<static>@...` functions for address ranges not covered by symbols.
  - comparison: `get_comparable_objs()` and `get_comparable_Module()` match load objects/modules across experiment groups.
- Dependencies: `Elf`, `Stabs`, `Module`, `Function`, `DbeFile`, `ExpGroup`, `Application`, `DbeSession`.
- Integration role: binary-tooling hub for symbolization and source/disassembly mapping.
- Risks:
  - heavy reliance on global session/application state and side-effectful lazy initialization;
  - comparison/module maps use basename fallbacks, which can create ambiguities;
  - synthesized static functions can hide symbol gaps but may blur true binary boundaries.

## `sources/binutils-gdb/gprofng/src/LoadObject.h`
- Purpose: declaration of the binary/load-object abstraction.
- Important symbols:
  - segment flags (`SEG_FLAG_DYNAMIC`, `SEG_FLAG_JVM`, etc.)
  - `seg_type` enum for text/data/bss/heap/stack/device
  - `Arch_status` enum for archive/debug-info loading outcomes
  - comparison bitmask constants (`CMP_PATH`, `CMP_RUNTIMEPATH`, `CMP_CHKSUM`)
- Key API: binary/debug access (`get_elf`, `openDebugInfo`, `read_stabs`), symbol lookup (`find_function`, `find_dbeinstr`, `find_module`), comparison helpers, and hide-function/hide-instruction creation.
- Important state: function/module vectors, module map, ELF/debug objects, runtime path, checksum, platform/word size, message queues.
- Integration role: shared object between experiments, modules, functions, and UI symbol consumers.
- Study notes: inherits both `HistableFile` and `DbeLock`, so read-stabs is intended to be thread-safe at the object level.

## `sources/binutils-gdb/gprofng/src/MachineModel.cc`
- Purpose: loads “machine model” definition files (`.ermm`) into the session and lists available models.
- Search/load behavior:
  - `find_mach_model()` looks in absolute path, current directory, `$HOME`, then install dir `../lib/analyzer/lib/machinemodels` under `run_dir`.
  - `load_mach_model()` strips `.ermm`, avoids reloading same model, can unload with empty name, parses file line-by-line, tokenizes quoted arguments, and currently accepts `INDXOBJDEF` plus comments.
  - unloading/remodeling removes memory objects previously associated with the old model via `MemorySpace`.
- Dependencies: `DbeSession`, `Command`, `Application`, `MemorySpace`, i18n, `read_line`, `parse_qstring`.
- Integration role: runtime extension point for custom index/memory-model definitions.
- Risks: parser is permissive but minimal; only a subset of commands is accepted, so malformed or unexpected directives fail at runtime with line-based diagnostics.

## `sources/binutils-gdb/gprofng/src/Makefile.am`
- Purpose: Automake build description for the `gprofng` source subtree.
- Important configuration:
  - builds shared library `libgprofng.la` from the large `CCSOURCES`/`CSOURCES` lists; relevant files in this manifest are all included.
  - sets include paths into binutils/common/opcodes/bfd and optional zlib via `@zlibdir@` / `@zlibinc@`.
  - exports locale/sysconf/libdir macros through `AM_CPPFLAGS`.
  - generates parser outputs `QLParser.tab.cc`/`.hh` from `QLParser.yy`, requiring Bison 3.0.4+.
- Binary outputs: `gprofng-archive`, `gprofng-collect-app`, `gprofng`, `gprofng-display-text`, `gprofng-display-src`, `gprofng-gmon`.
- Linkage notes: explicitly links `-lpthread -ldl`, plus `libopcodes`, `libbfd`, zlib, and `CLOCK_GETTIME_LINK`; comment documents a `-pthread`/`-nostdlib` libtool issue.
- Integration role: authoritative manifest tying these source files into the build and defining parser-generation/build-order constraints.
- Risks/study notes: parser source timestamp hack (`touch QLParser.tab.cc`) is build-system-sensitive; source list ordering matters for maintenance because the library is monolithic.
