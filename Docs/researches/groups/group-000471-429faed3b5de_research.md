## `sources/binutils-gdb/gprofng/src/PathTree.cc`
- Purpose: builds and queries the core call/path aggregation tree used by gprofng views. It ingests experiment packets, maps stack records or index expressions to `PathTree::Node`s, accumulates metric values into per-node slots, and later derives `Hist_data`, caller/callee views, leak/allocation call stacks, and flame-chart-oriented function trees.
- Important symbols:
  - `construct`/`init`/`fini`/`reset` manage lifecycle, phase changes, and incremental experiment ingestion.
  - `new_Node`, `find_path`, `find_desc_node`, `find_in_desc_htable` build tree structure.
  - `process_packets` scans `DataView` rows, filters metrics by packet type and metric expressions, and propagates metric values from leaf path to ancestors.
  - `compute_metrics` is the main readout path; it dispatches to `get_metrics`, `get_clr_metrics`, `get_cle_metrics`, `get_self_metrics` depending on `Hist_data::Mode`.
  - `ftree_*` builds a function-normalized mirror tree for flame charts.
  - `get_cstack_data`/`get_cstack_list` export leaf call stacks for leak/allocation reports.
- Dependencies: tightly coupled to `DbeView`, `DbeSession`, `Experiment`, `DataView`, `MetricList`/`Metric`, `Expression`, `CallStack`, `Hist_data`, `Function`/`Module`/`LoadObject`, `IndexObject`, `Emsgqueue`, and custom `Vector`/`Map` containers.
- Integration role: this is the bridge between raw sampled/event packets and nearly every aggregated call-path presentation. It also respects view mode, OpenMP internal trees, compare-mode object remapping, load-object visibility, and dynamically defined index spaces.
- Risks:
  - Heavy manual memory management: chunked node arrays, slot arrays, descendant vectors, and raw queue ownership make correctness fragile.
  - `allocate_slots` uses `delete` instead of `delete[]` for arrays allocated with `new[]`, which is visible UB/memory-corruption risk.
  - `process_packets` mutates metric condition specs for HWC metrics at runtime, so shared `Metric` objects may carry side effects across uses.
  - `compute_metrics` has intricate subtype/type conversions; the `VT_DOUBLE` total path uses `total.ll` in the `VT_ULLONG` branch, which looks suspicious.
  - Event reporting has at least one obvious copy/paste issue: deadlock packets are logged as `"race access events"`.
- Study notes:
  - Tree nodes store `instr` as a generic `Histable*`; the meaning is normalized later by `get_hist_obj`.
  - Inclusive/exclusive semantics are enforced during readout, not during ingestion.
  - `find_in_desc_htable` is only used for index-expression mode, where root descendants are hashed by `Histable::id`.
  - `fn_map` is a reverse index from `Function*` to linked lists of node indices and underpins many “by function” queries.

## `sources/binutils-gdb/gprofng/src/PathTree.h`
- Purpose: declares the `PathTree` API and most of its storage model. The class is a chunked, sparse metric tree with specialized helpers for callers/callees, self/all views, flame charts, and call-stack extraction.
- Important symbols:
  - `Node` stores `ancestor`, `descendants`, `instr`, and `funclist` linkage.
  - `Slot` stores metric id/type plus chunked per-node value arrays via `mvals`/`mvals64`.
  - `PtreePhaseStatus`, `PtreeComputeOption`, and `PathTreeType` control rebuild and query behavior.
  - Inline helpers `NODE_IDX`, `IS_MVAL_ZERO`, `ASN_METRIC_VAL`, `ADD_METRIC_VAL`, `SUB_METRIC_VAL`, `INCREMENT_METRIC` encode the low-level storage contract.
- Dependencies: depends on `Hist_data`, `Histable`, `Metric`, `Map`, `vec`, `dbe_structs`, and forward declarations supplied by surrounding gprofng headers.
- Integration role: exposes the public metric/query surface used by higher-level views and printers while keeping storage internals private.
- Risks:
  - Raw ownership everywhere; no RAII around `chunks`, `slots`, queues, or internal trees.
  - `NodeIdx` is `long`, so serialized assumptions about size are platform-sensitive.
  - `Slot` uses a union for typed metric storage; callers must respect `vtype` exactly.
  - `MAX_DESC_HTABLE_SZ` is declared but not enforced in the visible code.
- Study notes:
  - Storage is chunked at `CHUNKSZ = 16384`, so node indices are stable and cheap to address.
  - `make_deltas` and `make_ratios` are declared here but not shown in this subset.

## `sources/binutils-gdb/gprofng/src/PreviewExp.cc`
- Purpose: implements a lightweight `Experiment` subclass used to preview experiment metadata without fully processing packet data.
- Important symbols:
  - `experiment_open` resolves experiment/group directory, reads log and notes, and marks resumed incomplete experiments by zeroing `last_event`.
  - `preview_info` returns a label/value vector describing experiment/group status, header/comments, errors, warnings, and notes.
  - `mqueue_str` renders an `Emsgqueue` via `pr_mesgs` and trims the final newline.
- Dependencies: inherits from `Experiment`; uses `DbeSession`, `Emsg`, and `Print.cc` helper `pr_mesgs`.
- Integration role: likely backs quick preview UI/report flows where full event decoding would be too expensive.
- Risks:
  - Return values are heap-allocated strings collected in `Vector<char*>`; ownership is external and easy to leak.
  - Group failure handling relies on filename suffix `.erg` when directory resolution fails.
- Study notes:
  - `PreviewExp` explicitly acknowledges it does not process all packets, so timing fields can be intentionally incomplete.

## `sources/binutils-gdb/gprofng/src/PreviewExp.h`
- Purpose: declares the lightweight preview-only experiment wrapper.
- Important symbols:
  - Overrides `experiment_open`.
  - `preview_info` exposes the preview payload.
  - `getArgList` forwards `uarglist` from `Experiment`.
- Dependencies: `Experiment`, `vec`, and `Emsgqueue` via the implementation.
- Integration role: small adapter layer on top of `Experiment` for non-full-open workflows.
- Risks:
  - `is_group` is plain `int`; lifecycle/state is simple but manually managed.
- Study notes:
  - No additional data model beyond `is_group`; almost all behavior is inherited.

## `sources/binutils-gdb/gprofng/src/Print.cc`
- Purpose: central output formatter for gprofng reports. It supports plain text, HTML, delimiter-separated output, annotated source/disassembly, gprof-style caller/callee views, call trees, experiment summaries, and specialized heap/I/O/leak reports.
- Important symbols:
  - `er_print_common_display::open`, `print_output`, `get_output`, `header_dump` manage output destinations and common preambles.
  - `pr_load_objects`, `pr_mesgs`, `print_load_object`, `print_header` are shared report helpers.
  - `print_label`, `print_html_*`, `print_delim_*` generate tabular headers/rows in multiple formats.
  - `er_print_histogram` handles list/detail/gprof/annotated histogram-like outputs.
  - `dump_anno_file` and top-level `print_anno_file` generate annotated source/disassembly from `Module`/`DbeView` data.
  - `er_print_ctree`, `er_print_gprof`, `er_print_leaklist`, `er_print_heapactivity`, `er_print_ioactivity`, `er_print_experiment` each implement one report family.
- Dependencies: extensive use of `DbeView`, `DbeSession`, `Experiment`, `MetricList`, `Hist_data`, `Module`, `Function`, `DataObject`, `HeapData`, `FileData`, `CallStack`, `LoadObject`, `Stats_data`, `Ovw_data`, and utility/string helpers.
- Integration role: converts analysis structures into user-visible reports across CLI/export paths.
- Risks:
  - `print_output` shells out to `/usr/bin/lp` via `system`, interpolating printer name/path directly.
  - `get_output` reads `max - 1` bytes and NUL-terminates, which visibly drops one byte from a file-sized report.
  - CSV escaping is effectively absent: `csv_ize_name` just copies the string.
  - HTML generation is handwritten and includes malformed `</td></tt>` ordering for integer cells.
  - Annotated output and several error paths write directly to `stderr`, coupling formatting and diagnostics.
- Study notes:
  - Percentage columns are derived at print time from `Hist_data::get_percentage`.
  - Annotated output uses function-level totals from a separate `get_hist_data` call mainly to compute percentages.
  - Heap/I/O stack reports recover stack PCs by treating object ids as `stackId`s and calling `CallStack::getStackPCs`.

## `sources/binutils-gdb/gprofng/src/Print.h`
- Purpose: declares the reporting/output classes and free formatting helpers implemented in `Print.cc`.
- Important symbols:
  - `Print_params`, `Print_destination`, `Print_mode`.
  - Base class `er_print_common_display`.
  - Derived printers: `er_print_histogram`, `er_print_ctree`, `er_print_gprof`, `er_print_leaklist`, `er_print_heapactivity`, `er_print_ioactivity`, `er_print_experiment`.
  - Free helpers for headers, annotations, HTML, delimiter-separated output, and name escaping.
- Dependencies: `Metric`, `Hist_data`, `Ovw_data`, `Stats_data`, `Emsg`, `Exp_Layout`, `FileData`, `HeapData`, container helpers, and forward declarations for `DbeView`, `Experiment`, `Function`, `LoadObject`.
- Integration role: public interface for the printing subsystem used by the rest of gprofng.
- Risks:
  - Most APIs expose raw pointers and ownership transfer is implicit.
  - Formatting helpers are global functions rather than encapsulated strategies, so behavior is broadly shared and hard to isolate.
- Study notes:
  - `const char nl[]` and `tab[]` are shared formatting literals.
  - `Print_mode` here is about report style, while `Settings` also references a separate `PrintMode` enum for output encoding.

## `sources/binutils-gdb/gprofng/src/QLParser.h`
- Purpose: defines a small RAII result wrapper for the query-language parser interface.
- Important symbols:
  - `QL::Result` owns an input stream (`std::cin`-backed or stringstream-backed) plus parser output `Expression *out`.
  - `operator()()` transfers ownership of the parsed `Expression` and clears `out`.
- Dependencies: C++ iostreams and `Expression.h`.
- Integration role: gives the parser a uniform object containing both input source and eventual AST/result.
- Risks:
  - Copy/move behavior is not disabled; default copying would be unsafe because `out` is raw-owned and destructor deletes it.
- Study notes:
  - Destructor cleanup is specifically meant to make exception-based syntax error handling safe.

## `sources/binutils-gdb/gprofng/src/SAXParser.h`
- Purpose: declares a minimal Java-inspired SAX parser interface.
- Important symbols:
  - Pure virtual `parse(File*, DefaultHandler*)`, `isNamespaceAware()`, `isValidating()`.
  - Optional `reset()` default no-op.
- Dependencies: forward declarations for `File`, `DefaultHandler`, `SAXException`.
- Integration role: abstraction layer for XML parsing in the gprofng codebase.
- Risks:
  - Very small contract; behavior such as error reporting, entity handling, and feature support is entirely implementation-defined.
- Study notes:
  - The API is intentionally modeled after Java SAX naming.

## `sources/binutils-gdb/gprofng/src/SAXParserFactory.cc`
- Purpose: implements a tiny non-validating SAX-like parser and factory, plus private `Attributes` and exception classes.
- Important symbols:
  - `AttributesP` stores parallel `names`/`values` vectors.
  - `SAXException` and `SAXParseException` carry message and line/column metadata.
  - `SAXParserP` implements whole-file parsing with helpers `nextch`, `parseName`, `parseString`, `decodeString`, `parseAttributes`, `parseTag`, `parseDocument`.
  - `SAXParserFactoryP::newSAXParser` returns `SAXParserP`.
  - `DefaultHandler::dump_startElement` is a debug helper.
- Dependencies: `util`, `vec`, `DefaultHandler`, `SAXParser`, `SAXParserFactory`, `StringBuilder`, stdio/file APIs.
- Integration role: supplies an in-tree XML parser instead of relying on an external SAX library.
- Risks:
  - Reads the entire file into memory before parsing.
  - Parser is deliberately minimal: no namespace handling, no validation, limited entity decoding, and naive declaration/comment skipping.
  - `parseName` only accepts `[A-Za-z][A-Za-z0-9_]*`, excluding common XML name characters like `:`, `-`, and `.`.
  - `decodeString` only handles lowercase hex in `%XX%` and a few named entities.
  - Recursive `parseTag` can overflow on deeply nested XML.
- Study notes:
  - Error recovery is shallow: it reports via `DefaultHandler::error` and scans forward to the next `>`.
  - Text nodes are split into `characters` vs `ignorableWhitespace` based on whether any non-whitespace was seen.

## `sources/binutils-gdb/gprofng/src/SAXParserFactory.h`
- Purpose: declares the SAX parser factory abstraction.
- Important symbols:
  - `newInstance`, `newSAXParser`, `setFeature`, `getFeature`.
  - feature flags `namespaceAware` and `validating` with setters/getters.
- Dependencies: only forward declaration of `SAXParser`.
- Integration role: factory front door for XML parser creation.
- Risks:
  - `namespaceAware` and `validating` are not visibly initialized in the constructor here, so getters can be indeterminate until explicitly set.
  - Concrete implementation in this subset ignores the stored feature flags and always reports `false`.
- Study notes:
  - `DEFAULT_PROPERTY_NAME` exists for Java API parity but is not otherwise used in the visible header.

## `sources/binutils-gdb/gprofng/src/Sample.cc`
- Purpose: implements per-sample timing/usage normalization.
- Important symbols:
  - Constructor initializes timing labels and validation state.
  - `get_usage` lazily validates `PrUsage`.
  - `validate_usage` clamps negative time buckets to zero and ensures summed state time is at least `pr_rtime` by inflating sleep time.
- Dependencies: `Sample.h`, `util.h`, `Exp_Layout.h`, `PrUsage`.
- Integration role: a small data-quality guard for experiment overview/statistics code that consumes `PrUsage`.
- Risks:
  - Adjustment policy is lossy: any deficit versus `pr_rtime` is silently pushed into sleep time.
  - `validated` is toggled both in `get_usage` and `validate_usage`; harmless but easy to misread.
- Study notes:
  - `Experiment` is a friend and is responsible for populating raw sample fields.

## `sources/binutils-gdb/gprofng/src/Sample.h`
- Purpose: declares the `Sample` data holder for one experiment sample.
- Important symbols:
  - Accessors for labels, start/end times, number, and `PrUsage`.
  - Private `validate_usage`, raw fields, and `validated` flag.
- Dependencies: `dbe_types.h`; `PrUsage` is forward-declared.
- Integration role: lightweight container used by `Experiment` and sample-selection/overview logic.
- Risks:
  - Raw pointer ownership for `prusage` and C strings is manual.
- Study notes:
  - The class is intentionally narrow and mostly passive outside validation.

## `sources/binutils-gdb/gprofng/src/SegMem.h`
- Purpose: defines a small record describing a mapped segment or segment-backed object.
- Important symbols:
  - `Seg_mode` enum: `READ`, `WRITE`, `EXEC`, `UNKNOWN`.
  - Public fields `size`, `obj`, `base`, `load_time`, `unload_time`, `page_size`.
  - Private `file_offset` and `mode` with trivial setters/getters.
- Dependencies: `dbe_types.h` and forward-declared `Histable`.
- Integration role: likely part of load-object/segment mapping and address-to-object resolution.
- Risks:
  - No constructor means fields are uninitialized unless callers set them all explicitly.
- Study notes:
  - This is effectively a POD-plus-accessors type.

## `sources/binutils-gdb/gprofng/src/Settings.cc`
- Purpose: parses and stores default/session/view settings, especially from `.gprofng.rc`, and translates textual commands into internal flags for view mode, annotations, tabs, timeline behavior, search paths, compare mode, print mode, and load-object visibility.
- Important symbols:
  - Static command tables `comp_cmd`/`comp_vis` and `tlmode_cmd` drive string-to-flag parsing.
  - Constructors initialize defaults or deep-copy an existing `Settings`.
  - `read_rc` overloads load rc files from explicit path or from current dir, home, and system config.
  - `set_rc` tokenizes rc commands and dispatches through `Command::get_command`.
  - `set_view_mode`, `set_en_desc`, `proc_compcom`, `proc_thresh`, `proc_tlmode`, `proc_tldata`, `set_printmode`, `set_name_format`, `proc_tabs` implement the individual parsers.
  - `buildMasterTabList`, `updateTabAvailability`, `set_libexpand`, `get_lo_setting`, `set_libdefaults`, `add_pathmap` manage tab and library/path configuration state.
- Dependencies: `Command`, `Application`, `DbeSession`, `MemorySpace`, `StringBuilder`, `Emsgqueue`, `Table`, `util`, regex APIs, filesystem APIs, and many gprofng enums/types.
- Integration role: this is the configuration spine for default behavior across analysis and reporting. Many `DbeView` features later read these processed fields directly.
- Risks:
  - Precedence is subtle: `read_rc(bool)` reads current-dir rc first, then home, then system, and because most settings are “first one wins”, local settings dominate.
  - Manual string replacement often writes new heap strings without freeing old ones when overrides happen.
  - `set_libdefaults` visibly replaces `lo_expands` with a new vector without freeing the old contents first.
  - `read_rc(char *path)` allocates a temporary `Emsgqueue` and never frees it in the visible code.
  - Library visibility matches only on basename, so duplicate library names in different paths are indistinguishable.
- Study notes:
  - `ipc_or_rdt_mode` restricts rc processing to `ADDPATH` and `PATHMAP`.
  - Commentary settings combine multiple orthogonal controls: commentary-class bitmask, source visibility, source-metric visibility, hex visibility, thresholds, and compile-line flags.
  - `en_desc` supports `on`, `off`, or `=<regex>`; `check_en_desc` tests both lineage and target name.

## `sources/binutils-gdb/gprofng/src/Settings.h`
- Purpose: declares the `Settings` configuration object and exposes accessors/mutators used by session/view code.
- Important symbols:
  - Public APIs for rc loading, tab/state management, name/view/compare/print modes, annotation controls, timeline controls, pathmaps, and load-object expansion.
  - Protected storage for both raw rc strings and processed values.
  - Friend declarations for `DbeView` and `DbeSession`, which explains why many fields are not fully encapsulated.
- Dependencies: `gp-defs.h`, `Histable.h`, `MemorySpace.h`, `Metric.h`, `dbe_types.h`, `dbe_structs.h`, `enums.h`, `vec.h`, regex, and forward declarations.
- Integration role: shared settings model passed between application/session/view layers.
- Risks:
  - Mixed ownership model: some getters return borrowed pointers, others return duplicated strings.
  - Large mutable state surface plus friend access makes invariants easy to violate.
- Study notes:
  - `print_mode` here uses an enum named `PrintMode`, distinct from `Print_mode` in `Print.h`.
  - `preload_libdirs` is public data rather than accessor-based state.

## `sources/binutils-gdb/gprofng/src/SourceFile.cc`
- Purpose: manages source-file metadata, lazy source loading, source-line indexing, and association of source lines with functions and `DbeLine` objects.
- Important symbols:
  - Constructor sets file metadata, allocates `DbeFile`, initializes per-file function map, and synthesizes a `Histable` id using `Histable::SOURCEFILE`.
  - `readSource` loads the whole file, splits it into NUL-terminated lines in place, records inode/mtime, and validates existing `DbeLine` references.
  - `find_dbeline` returns or creates a `DbeLine`, with per-function variants linked by `dbeline_func_next`.
  - `get_functions` lazily forces all load objects/modules to `read_stabs()` so function associations for this source are populated.
- Dependencies: `DbeSession`, `Function`, `DbeFile`, `LoadObject`, `Module`, `DefaultMap`, `util`.
- Integration role: provides the source-side identity and line mapping used by annotated source/disassembly and line-level histograms.
- Risks:
  - Full-file read into memory can be expensive for large source files.
  - `get_functions` triggers a global walk over all load objects/modules in the session, so a seemingly local query has broad side effects and cost.
  - `set_name` duplicates the string without freeing any prior name.
- Study notes:
  - Source lines are stored as pointers into one owned backing buffer at `srcLines->get(0)`.
  - `dbeLines` caches line objects even before source text is loaded; `lines` is used once source-backed indexing is available.

## `sources/binutils-gdb/gprofng/src/SourceFile.h`
- Purpose: declares the `SourceFile` histable subtype.
- Important symbols:
  - `OpenStatus` tracks source availability state.
  - Accessors expose line count, inode, mtime, temp-file state, and line lookup.
  - `find_dbeline` overloads support line-only or function+line lookup.
  - Public `flags` includes `SOURCE_FLAG_UNKNOWN`.
- Dependencies: `Histable.h`, `Map.h`, forward declarations for template `Map`.
- Integration role: source-file abstraction consumed by modules, functions, annotation printers, and line-level histograms.
- Risks:
  - Internal state is partly public (`flags`), and lifecycle relies on callers respecting lazy-load behavior.
- Study notes:
  - `get_type()` returns `SOURCEFILE`, making this object a first-class `Histable` in the report pipeline.
