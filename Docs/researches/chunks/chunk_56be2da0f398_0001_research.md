# Chunk Research: chunk_56be2da0f398_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`
Line range: 1-5913

## Scope

This chunk is the opening slice of the Skylake-X perf PMU event JSON for uncore cache/home-agent events. It begins the top-level JSON array and contains event descriptor objects for `UNC_CHA_*` events through `UNC_CHA_TxR_VERT_CYCLES_NE.BL_AG0`; the last visible object is incomplete because line 5913 stops after its `PublicDescription` and its `UMask`, `Unit`, closing brace, and comma continue in the next chunk.

The range is data-only JSON, not executable C or Python. Its records are consumed by `tools/perf/pmu-events/jevents.py` to generate `pmu-events.c`, which is compiled into perf and later surfaced by `perf list`, event parsing, and Python bindings.

## APIs And Data Defined

- The public API surface is the event-name catalog in the `EventName` fields. In this chunk there are 550 visible `EventName` entries across 88 event-name families.
- All visible events target the `CHA` unit. `jevents.py` maps JSON `Unit: "CHA"` to Linux PMU name `uncore_cha`, so these names become uncore CHA aliases rather than core CPU aliases.
- Most records share the same schema: `BriefDescription`, `Counter`, `EventCode`, `EventName`, optional `Experimental`, `PerPkg`, optional `PublicDescription`, optional `Filter`, optional `Deprecated`, `UMask`, and `Unit`.
- Most events are package-scoped via `PerPkg: "1"`. Most use programmable counters `0,1,2,3`; TOR occupancy events use `Counter: "0"` because occupancy is constrained to counter 0.
- The common hardware encoding is `EventCode` plus `UMask`. `jevents.py` converts these into generated event strings such as `event=0x34,umask=0x11`, with optional `Filter` appended as extra config.
- `UNC_CHA_CLOCKTICKS` has no explicit `EventCode` in this slice; it is still a named event descriptor and relies on generator handling for well-known or default event encodings.
- `Experimental: "1"` appears on most entries, marking them experimental in generated metadata. A minority of events, such as selected directory and snoop families, omit it.
- `Deprecated: "1"` appears on several TOR insert/occupancy aliases, especially old IPQ/RRQ/WBQ/local/remote aggregate names. These remain listed but should be treated as compatibility aliases.

Major visible event families include:

- CMS agent credit accounting: `UNC_CHA_AG0_*` and `UNC_CHA_AG1_*` AD/BL credit acquired and occupancy events, split by transgress `TGR0` through `TGR5`.
- CHA bypass, clock, and power/maintenance counters: `UNC_CHA_BYPASS_CHA_IMC`, `UNC_CHA_CLOCKTICKS`, `UNC_CHA_CMS_CLOCKTICKS`, `UNC_CHA_CORE_PMA`, and `UNC_CHA_COUNTER0_OCCUPANCY`.
- Snoop, directory, HITME, and LLC behavior: `UNC_CHA_CORE_SNP`, `UNC_CHA_DIR_LOOKUP`, `UNC_CHA_DIR_UPDATE`, `UNC_CHA_HITME_*`, `UNC_CHA_LLC_LOOKUP`, and `UNC_CHA_LLC_VICTIMS`.
- Ring and mesh state: horizontal/vertical ring in-use events, ring bounce/starvation/throttle events, RxC/RxR queue inserts, rejects, retries, occupancy, bypass, and credit-starvation events.
- Memory and IO request tracking: `UNC_CHA_IMC_READS_COUNT`, `UNC_CHA_IMC_WRITES_COUNT`, `UNC_CHA_READ_NO_CREDITS`, `UNC_CHA_REQUESTS`, `UNC_CHA_IODC_*`, and `UNC_CHA_SF_EVICTION`.
- TOR transaction tracking: `UNC_CHA_TOR_INSERTS` and `UNC_CHA_TOR_OCCUPANCY`, with variants for IA, IO, IPQ, IRQ, PRQ, RRQ, WBQ, hit/miss, local/remote, request type, and several `config1=...` filters.
- Transgress egress tracking: `UNC_CHA_TxR_HORZ_*` families and the start of `UNC_CHA_TxR_VERT_*` families for ADS use, bypass, queue full/not-empty cycles, inserts, NACKs, occupancy, and starvation.

## Control Flow

There is no runtime control flow inside this JSON chunk. The effective build-time flow is:

1. The perf build rule runs `pmu-events/jevents.py` over `pmu-events/arch`.
2. `JsonEvent` instances read each object, lowercase `EventName`, normalize descriptions, map `Unit` to a PMU name, and construct event encodings from `EventCode`, `UMask`, and optional `Filter`.
3. Generated `pmu-events.c` stores `struct pmu_event` tables for the Skylake-X model.
4. Runtime perf code searches the generated tables for matching CPU/PMU mappings and exposes the names through `perf list`, event lookup, and Python dictionary conversion.

This chunk influences runtime behavior indirectly: selecting an event name such as `uncore_cha/event=...,umask=.../` depends on the generated record created from this JSON data.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Generated events configure uncore CHA PMU counters. At measurement time they affect perf event attributes, not kernel data structures in this source file.
- `PerPkg: "1"` tells perf metadata consumers that aggregation is package-level.
- `Counter` constrains legal counter assignment. The `UNC_CHA_TOR_OCCUPANCY.*` family's `Counter: "0"` is a hardware constraint that tools must preserve to avoid invalid scheduling.
- `Filter` values such as `config1=0x40233`, `config1=0x40433`, `config1=0x4b233`, `config1=0x4b433`, `config1=0x4b033`, `config1=0x40033`, `config1=0x49033`, and `config1=0x43C33` carry extra TOR match qualifications beyond the base event/umask.
- Public descriptions encode important semantic constraints, for example LLC lookup events require specific FMESI/state-selection behavior and TOR occupancy is accumulated per cycle rather than counted per insertion.

## Dependencies

- `sources/linux/tools/perf/pmu-events/Build` invokes `jevents.py` to generate `pmu-events.c` from JSON inputs under `pmu-events/arch`.
- `sources/linux/tools/perf/pmu-events/jevents.py` defines the parser and field mapping used by these records, including `unit_to_pmu("CHA") -> "uncore_cha"`.
- `sources/linux/tools/perf/pmu-events/README` documents the generated `pmu-events.c` and `pmu_events_map` flow that turns JSON event files into compiled perf tables.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps x86 CPU identifiers to model directories such as `skylakex`; that mapping decides when this file is used.
- `sources/linux/tools/perf/builtin-list.c` and `sources/linux/tools/perf/util/python.c` expose generated fields such as `EventName`, `Unit`, `BriefDescription`, `PublicDescription`, and metric/event metadata to users.
- Kernel PMU support for the `uncore_cha` PMU must exist at runtime; this JSON file supplies names and encodings, not the PMU driver.

## Risks And Invariants

- JSON validity is file-level, not chunk-level. This requested range starts a top-level array and ends inside an object, so validating only lines 1-5913 will report a syntax error even if the full file is valid.
- Event names are stable user-facing aliases. Renaming suffixes such as `.TGR0`, `.IA_MISS_DRD`, `.BL_CRD`, or `.AD_AG0` can break scripts that call `perf stat -e` by name.
- `EventCode`/`UMask` pairings must remain exact. Many adjacent records differ only by one mask bit; a copy/paste error can silently count a different transaction class.
- `Counter: "0"` on TOR occupancy events is a hardware scheduling invariant. Generalizing it to `0,1,2,3` would make perf accept invalid or misleading measurements.
- Deprecated entries should not be removed casually because they may preserve compatibility for old event names, but new documentation should prefer the replacement names mentioned in descriptions.
- `Filter` values are opaque config encodings in this source. They need cross-checking against Intel CHA filter-register documentation or adjacent model files before edits.
- Several descriptions contain apparent wording issues or truncation-like text, for example vertical full-cycle descriptions saying "Not Full" and repeated TOR text ending mid-sentence in some visible records. These may reflect upstream data and should not be "fixed" without source confirmation.
- The family naming is not perfectly uniform: `UNC_CHA_AG1_BL_CREDITS_ACQUIRED` uses `CREDITS` while nearby AG0 names use `CRD`. Consumers may rely on the existing spelling.

## Unresolved Cross-Chunk References

- The object beginning at line 5906 for `UNC_CHA_TxR_VERT_CYCLES_NE.BL_AG0` continues after line 5913; its `UMask`, `Unit`, closing brace, and subsequent records are outside this chunk.
- The rest of the `UNC_CHA_TxR_VERT_CYCLES_NE` family, including `BL_AG1` and `IV`, is outside this chunk, followed by later vertical inserts/NACK/occupancy/starvation families and additional uncore-cache content.
- Full JSON array closure and any trailing event families are outside this range, so duplicate-name and full-file schema validation require later chunks.
- Runtime interpretation of `config1` filters, TOR request type encodings, and CHA filter bitfields depends on hardware documentation and perf uncore driver behavior not present in this JSON chunk.
- Cross-model consistency with neighboring x86 PMU event directories such as other Skylake/Cascade Lake variants is not visible here and must be checked separately before changing encodings or descriptions.
