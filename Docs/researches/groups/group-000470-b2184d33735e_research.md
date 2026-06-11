## `sources/binutils-gdb/gprofng/src/Makefile.in`
Automake-generated build script for the gprofng `src` subtree. It builds `libgprofng.la` plus six frontends (`gprofng`, `gprofng-archive`, `gprofng-collect-app`, `gprofng-display-text`, `gprofng-display-src`, `gprofng-gmon`), wiring in `libbfd`, `libopcodes`, zlib, `-lpthread`, and `-ldl`, with include paths into sibling binutils directories.

Key configuration is in `CCSOURCES`/`CSOURCES`, `AM_CPPFLAGS`, `AM_CFLAGS`, and the `QLParser.tab.{cc,hh}` bison generation rule. Integration notes: installs `gprofng.rc` into `$(sysconfdir)` and adds legacy `gp-*` symlinks at install time; visible risk is the symlink loop includes `gp-display-html`, but no matching `gprofng-display-html` target appears in this file.

## `sources/binutils-gdb/gprofng/src/Map.h`
Defines a minimal abstract template map interface with `put/get/remove`, relation-aware lookup (`REL_LT`..`REL_GT`), and optional `keySet()` / `values()` enumeration. It depends only on `vec.h` and uses raw `Vector<T>*` pointers with default `NULL` implementations.

The `destroy_map` macro encodes ownership expectations: call `values()`, `Destroy(...)`, then `delete` the map. Study note: this interface is intentionally weakly typed around ownership and iteration, so concrete map implementations must document whether returned values are borrowed or owned.

## `sources/binutils-gdb/gprofng/src/Map2D.h`
Defines a 2D abstract map keyed by `(Key1_t, Key2_t)` with `put/get/remove` and relation-aware lookup on the second key only (`REL_EQ*`). `MapType` hints at implementation flavors (`Default`, `Interval`), but no storage or iteration contract is provided here.

This is a pure interface layer with no dependencies beyond the template itself. Risk: callers get no `keySet`/`values` equivalent, so any traversal or ownership semantics must come from concrete subclasses not shown here.

## `sources/binutils-gdb/gprofng/src/MemObject.cc`
Implements the tiny runtime behavior for `MemObj`, a `Histable` subtype representing one memory object. Construction stores the passed `id` and takes ownership of `_name`; destruction frees that name, and `convertto()` only succeeds for `MEMOBJ`.

Integration role is mostly to support `MemorySpace` lookups and histable polymorphism. Risk: the constructor does not copy `_name`, so callers must hand it heap-owned storage compatible with `free()`.

## `sources/binutils-gdb/gprofng/src/MemObject.h`
Declares `MemObj` as a `Histable` subclass, with `MemorySpace` as a friend and simple identity accessors. `get_type()` returns `MEMOBJ`, `get_name()` returns a duplicated string via `dbe_strdup`, and both `get_addr()`/`get_index()` expose the stored `id`.

This header depends on `Histable.h` and `util.h`. Study note: `name`/`id` are not declared here, so they are inherited from the histable base hierarchy and this class acts mostly as a typed wrapper.

## `sources/binutils-gdb/gprofng/src/MemorySpace.cc`
Implements dynamic memory-object type registration plus per-view memory-object resolution. `MemorySpace` owns a `HashMap<uint64_t, MemObj*>`, resolves its type through the static `dyn_memobj` registry, parses an index expression with `dbeSession->ql_parse`, lazily materializes `MemObj` instances in `lookupMemObject()`, and synthesizes user-facing names in `createMemObject()`.

Static APIs (`mobj_define`, `mobj_delete`, `getMemObjects`, `getMachineModelMemObjs`, `get_filter_keywords`) integrate memory-object definitions with the session, index-object registry, and filter UI metadata. Visible risks: global mutable state (`dyn_memobj`, `ordlist`) is process-wide and never cleaned up here, and the destructor calls `free(msindex_exp)` even though `msindex_exp` is declared as `Expression*`, which is an unsafe ownership mismatch unless `ql_parse` returns `malloc`-managed memory.

## `sources/binutils-gdb/gprofng/src/MemorySpace.h`
Declares `MemObjType_t` metadata and the `MemorySpace` controller. Instance state tracks the active memory-space subtype, parsed index expression, cached `Hist_data`, selected object, min/max indices, and special `<Unknown>` / `<Total>` objects; static methods manage the global registry of definable memory spaces.

Dependencies show this sits between expression parsing, metrics, histograms, and the hash-map container layer. Study note: most interesting behavior is private (`lookupMemObject`, `createMemObject`, `findMemObject`), which explains why `MemorySpace` is a data-fusion component rather than a plain model object.

## `sources/binutils-gdb/gprofng/src/Metric.cc`
Implements the display-layer wrapper around `BaseMetric`. The core responsibilities are subtype-specific naming in `set_subtype()`, visibility/value-style normalization (`get_vtype2`, `get_real_visbits`, `set_dmetrics_visbits`), command serialization (`get_mcmd`, `get_vis_str`), and legend layout in `legend_width()`.

The giant `switch` in `set_subtype()` is the visible mapping from metric enum kinds to localized names/abbreviations/units, so it is a maintenance hotspot tightly coupled to metric registration elsewhere. Risks: unexpected subtype combinations sometimes `abort()`, memory is manual for every display string, and legend formatting relies on fixed `MAX_LEN` buffers and hand-rolled wrapping logic.

## `sources/binutils-gdb/gprofng/src/Metric.h`
Declares `Metric` as a `BaseMetric` derivative with additional subtype, visibility, and display-string state. The nested `HistMetric` struct carries per-column rendering metadata (`width`, max widths, three legend lines, compare-mode indices), and inline helpers define visibility semantics such as `is_visible()`, `is_tvisible()`, and `is_time_val()`.

This header is the public contract used by metric-list construction and annotation rendering. Study note: `get_name()`/`get_abbr()` return internal pointers, not duplicates, so callers must treat them as borrowed.

## `sources/binutils-gdb/gprofng/src/MetricList.cc`
Builds and manages ordered metric lists for different view types (`MET_NORMAL`, `MET_CALL`, `MET_DATA`, `MET_INDX`, `MET_IO`, `MET_HEAP`, `MET_SRCDIS`). It expands `BaseMetric` registrations into visible `Metric` instances, parses textual metric specs in `parse_metric_spec()`, applies wildcard keywords (`any`, `all`, `hwc`, `bit`), updates rc-file defaults, and chooses fallback or explicit sort metrics.

Integration role is central: this is the bridge from user/config command syntax to concrete display metrics and sort state. Visible risks are subtle behavior and error-path complexity: hidden metrics are physically removed, omitted subtype prefixes are treated as static at parse time but widened later for dynamic metrics, and `parse_metric_spec()` contains an apparently stale `str += len_subtype` mutation that does nothing useful.

## `sources/binutils-gdb/gprofng/src/MetricList.h`
Declares the `MetricList` API for metric selection, sort selection, lookup, serialization, and debug printing. The important state is the owned `Vector<Metric*>`, the `MetricType`, and the active sort reference index plus reverse flag.

It depends on `Metric`, `DerivedMetrics`, and base enum/type definitions, but the visible implementation uses `DerivedMetrics` only as a placeholder parameter. Study note: this API deliberately exposes both high-level command parsing and low-level list mutation (`append`, `put`, `get`), so callers can treat it as either a parser product or an editable model.

## `sources/binutils-gdb/gprofng/src/Module.cc`
Implements the heaviest annotation pipeline in this subset: source/disassembly lookup, debug-info opening, archive-member extraction, metric computation, and annotated output assembly. `setFile()` resolves source/object/stabs paths and can extract `lib(foo.o)` members into temporary files; `openStabs()`/`openDisPC()` populate symbols and debug mappings; `get_data()` orchestrates per-line/per-instruction histograms, threshold highlighting, warnings, and final `Hist_data` assembly.

`set_src_data()`, `set_dis_data()`, `set_src()`, `set_dis()`, `set_ComCom()`, and `set_MPSlave()` are the visible merge engine that interleaves metrics, source text, compiler commentary, function banners, branch-target labels, datatype annotations, and inclusive callsite marks. Risks are high because the class mixes file-system side effects, cross-component caching, raw-pointer ownership, Java/native/archive special cases, and many failure paths; one visible hotspot is manual temp-file extraction and cleanup for archive members.

## `sources/binutils-gdb/gprofng/src/Module.h`
Declares `Module` as a `HistableFile` subtype representing one object module inside a load object. The public API centers on annotation (`get_data`, `getAddrs`, `read_stabs`), debug/data-object helpers, and comparable-object lookup; the class also publishes a large amount of mutable state such as timestamps, flags, function vectors, datatype metadata, and debug-file handles.

The enums `Anno_Errors` and `Anno_Types` are important integration contracts for UI/reporting code and are explicitly noted as duplicated in Java. Study note: this header shows `Module` is both a model object and a stateful annotation worker, which explains its breadth and high coupling.

## `sources/binutils-gdb/gprofng/src/Ovw_data.cc`
Implements overview/timeline slice aggregation from `Sample` data. The constructor walks a `DataView`, converts each sample’s `PrUsage` timings into an `Ovw_item`, computes duration, total LWP time, and average LWPs, while `extract_data()` buckets runtime into the fixed LMS display order plus a computed “Leftover” bucket.

`get_totals()` lazily aggregates all slices and caches the result; `sum()` merges another overview’s totals into this one; `get_labels()` returns localized labels for the display buckets. Visible risks: if `sample->get_usage()` returns `NULL`, the code allocates `new PrUsage` and never frees it here, and the comment explicitly warns that the bucket order must stay synchronized with several other files.

## `sources/binutils-gdb/gprofng/src/Ovw_data.h`
Declares the overview data container and the `Ovw_item` record layout. `OVW_LMS_STORAGE` fixes the display order of CPU/runtime states, while each `Ovw_item` stores per-bucket `Value`s, totals, timestamps, LWP aggregates, labels, and the value tag.

This header is a compact schema for timeline visualization data. Study note: the inline `size()`/`fetch()` APIs expose the class mostly as a read-only collection once constructed.

## `sources/binutils-gdb/gprofng/src/PRBTree.cc`
Implements a persistent red-black tree keyed by address (`Vaddr`) and versioned by timestamp (`hrtime_t`). The design stores up to `NPTRS` timestamped child-pointer versions per node, snapshots historical roots in `roots`/`times`, supports monotonic-time `insert()` and `remove()`, and offers floor/ceiling/exact lookup through `locate()`, `locate_up()`, and `locate_exact_match()`.

This is an algorithmically interesting utility used for time-versioned searches without mutating older tree versions. Visible risks: `values()` caches the node-item list once and never invalidates it after later inserts/removes, `ASSERT` is compiled out, and the container is fully `void*`-based with no type safety.

## `sources/binutils-gdb/gprofng/src/PRBTree.h`
Declares the persistent red-black tree structure and its internal `LMap` node format. Important configuration is `NPTRS` (set to 5), which trades memory for fewer full node copies by allowing several timestamped child pointers per node before path-copying kicks in.

The public API is intentionally small: insert, remove, three lookup modes, and `values()`. Study note: the timestamp monotonicity rule is part of the contract even though it is enforced only by returning `false` on out-of-order updates.
