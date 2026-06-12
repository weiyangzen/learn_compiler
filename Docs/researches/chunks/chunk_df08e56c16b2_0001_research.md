# Chunk Research: chunk_df08e56c16b2_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json`
Line range: 1-5326

## Scope

This chunk is the opening slice of the Ice Lake Xeon uncore IO PMU event table used by Linux `perf`. It starts the top-level JSON array and contains 430 complete event objects, from `UNC_IIO_BANDWIDTH_IN.PART0_FREERUN` through `UNC_M2P_AG0_AD_CRD_OCCUPANCY0.TGR2`. The requested range ends at line 5326 inside the next event object, `UNC_M2P_AG0_AD_CRD_OCCUPANCY0.TGR3`, so the chunk is not standalone valid JSON by itself even though the complete source file is valid JSON.

The visible records are data definitions, not executable code. They describe symbolic PMU aliases for Ice Lake Xeon integrated IO (`IIO`), IIO free-running counters (`iio_free_running`), and the beginning of M2PCIe CMS credit counters (`M2PCIe`). Every complete object in this chunk has `PerPkg: "1"`, so the events are intended to be package-scoped uncore aliases rather than per-core aliases.

## APIs And Data Defined

The API surface is the set of perf event aliases exposed after `jevents.py` converts this JSON into generated `pmu-events.c`. The important schema fields visible here are:

- `EventName`: symbolic alias, lowercased by `jevents.py` before emission.
- `EventCode`: raw event selector, including normal IIO selectors such as `0xC0`, `0xC1`, `0x83`, `0x84`, and free-running selector `0xff`.
- `UMask`: unit mask appended as `umask=...` when nonzero.
- `PortMask`: IIO channel/port selector appended by `jevents.py` as `ch_mask=...`.
- `FCMask`: flow-control selector appended as `fc_mask=...`.
- `Counter`: allowed counter set. Most programmable events use `0,1,2,3`, but some groups restrict to `0,1` or `2,3`, and the free-running bandwidth events pin counters `1` through `8`.
- `Unit`: perf PMU name mapping input. Counts in this chunk are 407 `IIO`, 9 `iio_free_running`, and 14 `M2PCIe`.
- `BriefDescription` and `PublicDescription`: short and long text surfaced by `perf list`; 407 of the 430 complete records include `PublicDescription`.
- `Experimental`: marker present on 329 complete records.

Complete visible event-family coverage:

- Lines 2-100: IIO free-running bandwidth parts 0-7, normal `UNC_IIO_CLOCKTICKS`, and free-running IIO clockticks.
- Lines 101-331: PCIe completion-buffer insert and occupancy events for completions with data, including all-parts aliases and per-part aliases.
- Lines 332-1355: `UNC_IIO_DATA_REQ_BY_CPU` data volume requested by CPU for CFG, IO, MEM, and PEER read/write categories, with IOMMU and per-port variants.
- Lines 1356-2241: `UNC_IIO_DATA_REQ_OF_CPU` inbound data requested of CPU for ATOMIC, CMPD, MEM, MSG, and PEER categories.
- Lines 2242-2397: inbound arbitration request and winner events.
- Lines 2398-2661: `UNC_IIO_IOMMU0`, `UNC_IIO_IOMMU1`, and `UNC_IIO_IOMMU3` lookup, hit, miss, cache-fill, invalidation, and access-count aliases.
- Lines 2662-2793: mask match AND/OR events.
- Lines 2794-3081: miscellaneous outstanding/request-target/outbound/PWT aliases, including a deprecated misspelled outstanding-request alias.
- Lines 3082-3263: PCIe completion request categories for cache-line, normal, and pass-through completions.
- Lines 3264-3273: `UNC_IIO_SYMBOL_TIMES`.
- Lines 3274-5170: `UNC_IIO_TXN_REQ_BY_CPU` and `UNC_IIO_TXN_REQ_OF_CPU` transaction-count equivalents for the earlier CPU/IIO request categories.
- Lines 5171-5324: start of M2PCIe CMS Agent0 AD credit acquired and occupancy aliases for transgress IDs.

There are no `MetricName`, `MetricExpr`, or `ScaleUnit` entries in this chunk. It defines raw events only, not derived metrics.

## Control Flow

This chunk has no runtime branches or functions. Its effective control flow is build-time and lookup-time:

1. `tools/perf/pmu-events/jevents.py` reads JSON event records from `tools/perf/pmu-events/arch/...`.
2. For each record, `JsonEvent` maps fields into a generated `pmu_event`: `EventName` becomes the alias name, `BriefDescription`/`PublicDescription` become descriptions, `Unit` is converted to a PMU name, and `EventCode` starts the raw event encoding.
3. Optional event fields are appended in a fixed order. In this chunk, `PortMask` becomes `ch_mask=...`, `FCMask` becomes `fc_mask=...`, and `UMask` becomes `umask=...`.
4. The generated `pmu-events.c` table is compiled into perf. At runtime, perf chooses the Ice Lake Xeon model table through `arch/x86/mapfile.csv` and exposes these aliases through `perf list` and event parsing.
5. When a user selects one of these aliases, perf programs the corresponding uncore PMU instance and masks.

Because the chunk is declarative, ordering mostly affects generated table order and user-facing list order. Semantics come from exact field values and names, especially event code, unit mask, port mask, flow-control mask, PMU unit, and counter constraints.

## State And Data Effects

The JSON itself has no mutable state. Its generated data affects perf-visible state by defining which Ice Lake Xeon uncore IO events can be named and how those names are encoded for kernel PMU programming.

The visible aliases model several kinds of hardware state:

- IIO clock and bandwidth counters, including free-running counters that increment independent of normal programmable counter allocation.
- PCIe completion buffer insertions and occupancy, split by all parts or per port/part.
- CPU-originated requests to card CFG/IO/MEM/peer spaces, counted as either data doublewords or transactions.
- IO-originated requests of CPU, including memory reads/writes, completions with data, atomics, messages, and peer traffic.
- IOMMU cache, lookup, memory-access, and invalidation activity.
- Inbound arbitration pressure and winners.
- Outstanding request occupancy, target matching, outbound issued requests, and symbol times.
- M2PCIe CMS Agent0 AD credit acquisition and occupancy for visible transgress IDs.

The `PortMask` values encode per-part routing. The common all-parts value is `0xFF`/`0xff`, part 0-7 values are `0x01` through `0x80`, and IOMMU-oriented variants use higher masks such as `0x100` and `0x200`. Many data and transaction records pair these masks with `FCMask: "0x07"`, while completion-buffer groups use `FCMask: "0x04"`.

## Dependencies

- `sources/linux/tools/perf/pmu-events/README` documents that `jevents` processes architecture JSON files before perf itself is built and generates `pmu-events.c`.
- `sources/linux/tools/perf/pmu-events/jevents.py` is the direct schema consumer. In the visible implementation, it lowercases `EventName`, stores descriptions, maps `Unit` through `unit_to_pmu`, stores `PerPkg`, and converts `PortMask`, `FCMask`, and `UMask` into encoded event string fields.
- `sources/linux/tools/perf/pmu-events/Build` contains the build rules that generate `pmu-events.c` from PMU event JSON inputs.
- `sources/linux/tools/perf/util/pmu.c`, `sources/linux/tools/perf/util/pmu.h`, `sources/linux/tools/perf/builtin-list.c`, and `sources/linux/tools/perf/util/python.c` consume generated PMU event tables for alias creation, listing, and Python exposure.
- `sources/linux/tools/perf/tests/pmu-events.c` validates generated event-table behavior and description fallback behavior.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps Intel family/model `GenuineIntel-6-6[AC]` to the `icelakex` directory, making this JSON part of the selected Ice Lake Xeon perf event set.

## Risks And Invariants

- The chunk boundary is not object-aligned. A chunk-local JSON parser will fail unless it either reads the whole file or truncates at the last completed object on line 5324.
- Exact field spelling is part of the generator contract. `PortMask`, `FCMask`, `UMask`, `PerPkg`, and `EventName` have known handling in `jevents.py`; misspelling one silently drops generated encoding or metadata.
- `EventName` uniqueness and stable spelling matter because perf users and metric formulas refer to these aliases. The chunk includes `UNC_IIO_NUM_OUSTANDING_REQ_FROM_CPU.TO_IO`, a visible misspelling marked deprecated in its description and aliasing `UNC_IIO_NUM_OUTSTANDING_REQ_FROM_CPU.TO_IO`; both names may be intentionally preserved for compatibility.
- Counter constraints are hardware contract data. Accidentally broadening `Counter` from `0,1` or `2,3` to `0,1,2,3`, or changing free-running counter numbers, could produce aliases perf can name but hardware cannot count correctly.
- Public descriptions are user-facing and sometimes encode port topology. At lines 161-219, several `UNC_IIO_COMP_BUF_INSERTS.CMPD.PART3` through `PART7` descriptions mention mismatched `Part` numbers even though the event names and `PortMask` values identify the intended parts. That may be copied source text, but it is a review risk for documentation accuracy.
- Hex spelling varies by case (`0xC2` and `0xc2`, `0xFF` and `0xff`). `jevents.py` canonicalizes values for generated event strings, so this is likely safe, but string-based validators should normalize numerically.
- All complete records are package-scoped with `PerPkg: "1"`. Removing that field from any record could change aggregation and display semantics for uncore PMUs.
- Many families are generated by repeated masks over part IDs or transaction classes. Copy/paste errors in one row can compile cleanly but point an alias at the wrong port, flow-control class, or event code.
- No metrics are defined here, so downstream metric files that reference these aliases depend on exact raw event names but are not visible in this chunk.

## Unresolved Cross-Chunk References

- The `UNC_M2P_AG0_AD_CRD_OCCUPANCY0.TGR3` object starts at line 5325 and continues after the requested range. Its full field set and closing brace must be read from the next chunk.
- Later M2PCIe credit occupancy/acquired families, additional agents, and any remaining IIO/M2PCIe aliases for this file are outside this chunk.
- The closing `]` for the JSON array is outside this chunk, so whole-file validity, duplicate-name checks across the full table, and final object ordering require later chunks.
- Cross-file metrics that may reference these events are not present in `uncore-io.json`; they would need to be checked in neighboring Ice Lake Xeon metric JSON files.
- The actual kernel PMU driver support for `IIO`, `iio_free_running`, and `M2PCIe` units is outside this JSON. This chunk only defines perf aliases and raw encodings, not PMU discovery or programming code.
