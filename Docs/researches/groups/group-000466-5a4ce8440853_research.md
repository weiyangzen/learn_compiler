## `sources/binutils-gdb/gprofng/src/DbeView.cc`
- **Purpose:** Implements `DbeView`, the per-window/per-analysis view state for gprofng. It owns view-local settings, experiment enable/filter state, cached `Hist_data` tables, metric lists, selection state, and filtered event views.
- **Important symbols/configuration:** `phaseIdx` is the main invalidation/version counter. Core caches are `func_data`, `line_data`, `pc_data`, `src_data`, `dis_data`, call/data/IO/heap histograms, `dataViews`, and per-index-space `indx_data`. Filter state is split between old numeric filters (`FilterSet`/`FilterNumeric`) and parsed expression filters (`cur_filter_expr`, `cur_filter_str`, `prev_filter_str`).
- **Dependencies:** Heavy coordination with `DbeSession`, `Settings`, `PathTree`, `DataSpace`, `MemorySpace`, `IOActivity`, `HeapActivity`, `MetricList`, `Experiment`, `LoadObject`, `Module`, `Function`, `CallStack`, `DataDescriptor`, `DataView`, and `Expression`.
- **Integration role:** This is the central adapter from session/global data to UI/report-friendly material. It builds metric lists, computes histograms through `PathTree`/spaces, creates filtered packet views, supports experiment comparison, and emits debug dumps for clock/sync/IO/HWC/heap/GC event streams.
- **Risks:** Very high raw-pointer and manual-lifetime complexity; many reset paths must stay consistent. Compare-mode mutates shared metric lists in place. `adjust_filter()` temporarily rewrites `cur_filter_expr` during per-experiment filtering. There are visible maintenance smells: duplicated metric-reset logic, comments questioning intentional fallthrough/ignored cases, `setSort()` defaulting `str_dsort` from `Command::DEFAULT_METRICS`, `dump_sync()` printing one line to `stderr` instead of `out_file`, and `dump_iotrace()` reading `FileSystem_type` from `PROP_CPUID`, which looks suspicious from the visible code.
- **Study notes:** Follow `reset() -> reset_data() -> purge_events()` for invalidation semantics, then `get_metric_list()` / `set_compare_mode()` for metric expansion, then `get_filtered_events()` and `get_hist_data()` for the actual dataflow into reports and UI panes. Library visibility/show-hide logic is embedded here via `constructShowHideStack()`.

## `sources/binutils-gdb/gprofng/src/DbeView.h`
- **Purpose:** Declares the `DbeView` API and exposes most view-facing controls for metrics, sorting, filtering, experiment enablement, source/disassembly display options, and event/histogram retrieval.
- **Important symbols/configuration:** Public cache members (`func_data`, `src_data`, `iofile_data`, etc.), selection members (`sel_obj`, `sel_dobj`, `sel_binctx`, `sel_idxobj`), view flags (`ompDisMode`, `filterHideMode`, `showAll`, `showHideChanged`, `newViewMode`), and the `DbeView_status` enum.
- **Dependencies:** Pulls in `DerivedMetrics`, `Hist_data`, `Metric`, `Settings`, `PathTree`, `Table`, and forward declarations for most profiling/data model classes.
- **Integration role:** This header is effectively the contract between the analyzer/UI/reporting code and the profiling back-end view state. Most user-facing toggles are thin wrappers around `Settings`, while heavy operations route into the implementation in `DbeView.cc`.
- **Risks:** The class has a very broad surface area and exposes many mutable members publicly, so invariant enforcement is weak. Ownership is entirely raw-pointer based.
- **Study notes:** The header shows the architectural split clearly: settings wrappers, metric/filter control, histogram/event access, selection handling, and debug dump helpers.

## `sources/binutils-gdb/gprofng/src/DefaultHandler.h`
- **Purpose:** Defines a minimal SAX-like callback interface modeled after Java’s `org.xml.sax.helpers.DefaultHandler`.
- **Important symbols/configuration:** `Attributes` abstract interface, `SAXException`, `SAXParseException`, and `DefaultHandler` with document/element/text callbacks plus default `warning`, `error`, and `fatalError` behavior.
- **Dependencies:** Standalone; no STL or parser implementation shown here.
- **Integration role:** Intended as the callback contract for an XML parser elsewhere in gprofng.
- **Risks:** Exception ownership is unconventional: `warning`/`error` delete the passed exception, while `fatalError` throws the pointer (`throw ( e)`), so caller/callee ownership must match exactly. APIs use mutable `char *` instead of `const char *`.
- **Study notes:** This is intentionally Java-inspired rather than idiomatic modern C++; treat it as a compatibility shim, not a general XML framework.

## `sources/binutils-gdb/gprofng/src/DefaultMap.h`
- **Purpose:** Implements a simple generic `Map<Key_t, Value_t>` using chunked storage, a sorted index for binary search, and a tiny direct-mapped hash cache.
- **Important symbols/configuration:** `CHUNK_SIZE = 16384`, `HTABLE_SIZE = 1024`, `Entry`, `index` (`Vector<Entry*>` sorted by key), and `hashTable` as a one-entry-per-bucket fast path.
- **Dependencies:** `vec.h`, `Map.h`, `assert.h`.
- **Integration role:** General-purpose internal container used where keys are orderable and map semantics are simple. `Dwarf` code uses it for DIE/type lookup.
- **Risks:** `remove()` is unimplemented and asserts. `clear()` resets logical contents but does not free chunks. Hashing is just a cast of the key to `unsigned long`, so it assumes integer/pointer-like keys. Hash buckets are not chained; collisions merely fall back to binary search.
- **Study notes:** Performance model is “cheap appendable storage + binary-search index + opportunistic cache,” not a full hash map.

## `sources/binutils-gdb/gprofng/src/DefaultMap2D.h`
- **Purpose:** Builds a 2D map abstraction as an outer `DefaultMap<Key1_t, Map<Key2_t, Value_t>*>` and per-key inner maps.
- **Important symbols/configuration:** `type` chooses inner map implementation: `Default` uses `DefaultMap`, `Interval` uses `IntervalMap`.
- **Dependencies:** `DefaultMap.h`, `IntervalMap.h`, `Map2D.h`, `vec.h`.
- **Integration role:** Provides a sparse cartesian-product mapping without requiring a dedicated 2D storage structure.
- **Risks:** `remove()` is unimplemented and asserts. No explicit clear/reuse API. Lifetime of inner maps is managed indirectly via `map2list->destroy()`.
- **Study notes:** Lookup behavior is only as rich as the inner map type; relation mapping in `get(..., rel)` translates `Map2D` relations into inner `Map` relations.

## `sources/binutils-gdb/gprofng/src/DerivedMetrics.cc`
- **Purpose:** Implements a tiny derived-metric engine. Definitions are parsed into a small expression tree and later mapped/evaluated against metric vectors.
- **Important symbols/configuration:** Internal `definition` nodes with `name`, textual `def`, `op`, `arg1`, `arg2`, and `index`. Supported ops are only `opPrimitive` and `opDivide`.
- **Dependencies:** `DerivedMetrics.h`, `util.h`, `strings.h`.
- **Integration role:** Used by `DbeView::get_hist_data()` and metric-list setup so derived columns such as `CPI` or `IPC` can be requested while automatically pulling in base dependencies.
- **Risks:** Expression language is minimal; only division is parsed. `_username` is accepted by `add_definition()` but ignored in the implementation shown. No cycle/general-expression handling. `construct_map()` encodes mappings with sign tricks that are compact but non-obvious.
- **Study notes:** Key flow is `add_definition()` at startup, `construct_map()` to align requested metrics with definition indices, `get_dependencies()` to materialize hidden prerequisites, and `eval()` to fill derived values in place.

## `sources/binutils-gdb/gprofng/src/DerivedMetrics.h`
- **Purpose:** Declares the `DerivedMetrics` container and evaluation API.
- **Important symbols/configuration:** `add_definition`, `construct_map`, `eval_one_item`, `eval`, `fill_dependencies`, `get_dependencies`, and `items` (`Vector<definition*>`).
- **Dependencies:** `BaseMetric.h`, `Metric.h`, plus `Vector` transitively.
- **Integration role:** Public interface consumed by metric-list and histogram-building code when derived metrics are enabled.
- **Risks:** The opaque `definition` forward declaration hides a nontrivial internal representation; callers only see raw pointers and integer maps.
- **Study notes:** This header is small because most semantics live in `DerivedMetrics.cc`; the key concept is that derived metrics are predeclared formulas, not ad hoc parsed user expressions.

## `sources/binutils-gdb/gprofng/src/Disasm.cc`
- **Purpose:** Wraps GNU binutils disassembly APIs to format instructions, addresses, hex bytes, and symbolic branch/call targets for gprofng.
- **Important symbols/configuration:** `Disasm::disasm_open()`, `get_disasm()`, `print_address_func()`, `read_memory_func()`, `MAX_DISASM_STR = 2048`, `hex_visible`, `addr_fmt`, and `need_swap_endian`.
- **Dependencies:** binutils disassembler interfaces (`disassemble.h`, `dis-asm.h`, `demangle.h`), plus gprofng `DbeSession`, `Elf`, `Stabs`, `Function`, `StringBuilder`, and `Data_window`.
- **Integration role:** Supplies formatted disassembly text and symbol resolution for source/disassembly views and likely report output.
- **Risks:** Endianness setup in `disasm_open()` is odd: `dis_info.endian` is assigned big, then little, then unknown unconditionally before target init. Architecture setup is explicit for AArch64/x86-64 but leaves several platforms as `bfd_arch_unknown`. Disassembly is capped to a local 2 KB buffer. `symbol_at_address_func()` always returns `NULL`, limiting symbol help from libopcodes.
- **Study notes:** The important integration points are `print_address_func()` for branch target prettification and `map_PC_to_func()` / `get_funcname_in_plt()` for gprofng-specific symbol naming.

## `sources/binutils-gdb/gprofng/src/Disasm.h`
- **Purpose:** Declares the `Disasm` wrapper class around libopcodes disassembly.
- **Important symbols/configuration:** Constructor takes `Platform_t` and optional `Stabs*`; public methods include `get_disasm`, `set_img_name`, `set_addr_end`, `set_hex_visible`, `map_PC_to_func`, and `get_funcname_in_plt`.
- **Dependencies:** `disassemble.h`, forward declarations for `Data_window`, `Stabs`, `StringBuilder`, `Function`, and `Platform_t`.
- **Integration role:** Header consumed by any gprofng component that needs instruction text for real functions or dynamic functions.
- **Risks:** `get_disasm_hndl()` and `get_instr_size()` are declared here but not implemented in the visible `.cc`, so their behavior depends on unseen code or dead declarations.
- **Study notes:** `inst_addr` and `dis_str` are intentionally public-ish working state used by libopcodes callbacks.

## `sources/binutils-gdb/gprofng/src/Dwarf.cc`
- **Purpose:** Implements the higher-level DWARF integration layer: compile-unit traversal, function/module/source extraction, memop datatype reconstruction, and DWARF range-list parsing.
- **Important symbols/configuration:** Internal `Dwr_type` models DWARF type DIEs for hwc/memory profiling metadata. `Dwarf_cnt` carries recursive traversal context. Main entry points are `archive_Dwarf()`, `srcline_Dwarf()`, `read_hwcprof_info()`, `get_ranges()`, and `get_debug_rnglists()`.
- **Dependencies:** `Elf`, `Stabs`, `DwarfLib`, `DataObject`, `Function`, `LoadObject`, `Module`, `DefaultMap`, `Symbol`, and global `dbeSession`.
- **Integration role:** Bridges raw DWARF parsing into gprofng’s semantic objects: `Module`, `Function`, `SourceFile`, `DataObject`, branch-target info, and per-instruction memop metadata.
- **Risks:** Deep recursive parsing with manual offset management is fragile. DWARF 5 support is partial; the code explicitly notes unimplemented `startx`/`addr`-table variants. Some logic is quirky, such as repeated null checks in `get_linkage_name()` and dependence on custom path splitting (`StrChr(':')`).
- **Study notes:** Read this after `DwarfLib.*`: `Dwarf.cc` is the semantic layer that decides what parsed DIE information means to the profiler.

## `sources/binutils-gdb/gprofng/src/Dwarf.h`
- **Purpose:** Declares the high-level `Dwarf` facade and enumerates Sun/ICC DWARF extensions that gprofng understands.
- **Important symbols/configuration:** Extension `DW_AT_*`, `DW_TAG_*`, and `DW_LANG_SUN_Assembler` constants; `Dwarf` members for all relevant debug sections and cached CU/rnglist state.
- **Dependencies:** `dwarf2.h`, `Stabs.h`, `dbe_structs.h`, `DwarfLib.h`.
- **Integration role:** Public entry point from `Stabs`/ELF-side code into DWARF-backed symbol/source/type processing.
- **Risks:** The API exposes section pointers and status fields directly, so callers can easily depend on internal state layout.
- **Study notes:** The extension constants are important context for the memop and codeflags features seen later in `Dwarf.cc`.

## `sources/binutils-gdb/gprofng/src/DwarfLib.cc`
- **Purpose:** Implements the low-level DWARF reader: section cursors, abbrev/DIE decoding, line-table parsing, location-expression decoding, CU parsing, inline-subroutine capture, and range-list handling.
- **Important symbols/configuration:** `DwrSec` for endian-aware bounded reads; `DwrCU` for per-CU state; `DwrLineRegs` for `.debug_line`; `Dwr_Tag`/`Dwr_Attr` for decoded DIE attributes; `Dwr_rng_entry` for DWARF 5 `.debug_rnglists`.
- **Dependencies:** `Dwarf.h`, `DwarfLib.h`, `Elf`, `Function`, `Module`, `DbeArray`, `DbeSession`, `Symbol`, plus many DWARF constants from `dwarf2.h`.
- **Integration role:** This is the parser backend used by `Dwarf.cc`. It turns raw bytes into CUs, source paths, PC-to-line mappings, function/source declarations, inlined-subroutine ranges, and symbol associations.
- **Risks:** Large manual parser with many switch statements and partial form/opcode coverage; several unknown/default cases `assert()`. Lifetime mixes borrowed section strings with allocated canonicalized paths. DWARF 5 support exists but is selective. Parser correctness relies on careful `offset/size` mutation across nested traversals.
- **Study notes:** Best reading path is `DwrSec` primitives -> `DwrCU::build_abbrevTable()` / `set_die()` -> `parse_cu_header()` / `parseChild()` -> `DwrLineRegs` line program. The debug dump helpers are extensive and useful for tracing parser state.

## `sources/binutils-gdb/gprofng/src/DwarfLib.h`
- **Purpose:** Declares the internal DWARF parsing types used by `DwarfLib.cc` and higher-level `Dwarf.cc`.
- **Important symbols/configuration:** `DwrSec`, `DwrFileName`, `DwrLine`, `DwrInlinedSubr`, `DwrLineRegs`, `Dwr_Attr`, `Dwr_Tag`, `DwrLocation`, `DwrAbbrevTable`, `Dwarf_cnt`, `ExtRange`, `Dwr_rng_entry`, `source_t`, and `DwrCU`.
- **Dependencies:** `dwarf2.h` and forward declarations for gprofng semantic objects (`Function`, `Module`, `SourceFile`, `Symbol`, `DefaultMap`, `Vector`, `DbeArray`).
- **Integration role:** Defines the parser’s data model and the interface between low-level readers and higher-level DWARF consumers.
- **Risks:** Raw-pointer ownership is pervasive, and many structs expose mutable fields directly. Type aliases intentionally mirror DWARF scalar encodings, so width assumptions matter.
- **Study notes:** This header is the map of the DWARF subsystem. `DwrCU` is the core parser object; `DwrSec` is the byte-reader foundation; `DwrLineRegs` handles line programs; `Dwarf_cnt` carries contextual semantic state during recursive DIE walks.
