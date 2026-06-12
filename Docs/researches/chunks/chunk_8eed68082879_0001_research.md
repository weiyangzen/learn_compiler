# Chunk Research: chunk_8eed68082879_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-cache.json`
Line range: 1-5273

## Scope

This chunk is the opening portion of the Snow Ridge X uncore cache PMU event table used by Linux perf. It starts the top-level JSON array and contains CHA, or Caching/Home Agent, uncore events for Snow Ridge X through the beginning of the `UNC_CHA_TOR_INSERTS.IA_MISS_CRD_PREF` object. The requested line range is not a complete JSON document: line 5273 falls inside that object, whose remaining fields and closing brace continue after this chunk.

The visible data is declarative, not executable code. It defines perf event metadata consumed by `tools/perf/pmu-events/jevents.py` to generate compact C event tables for perf. All complete event objects in this range have `Unit: "CHA"` and `PerPkg: "1"`, so `jevents.py` maps them to the uncore CHA PMU name rather than to a core PMU.

## APIs And Data Defined

- The public data API is a JSON array of event dictionaries. Each dictionary describes one perf-visible event or subevent using keys such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, `PublicDescription`, `Experimental`, and `Deprecated`.
- There are 489 complete event objects wholly inside lines 1-5273. A 490th object starts at line 5267 but is incomplete within the requested range.
- The first complete event is `UNC_CHA_AG0_AD_CRD_ACQUIRED0.TGR0`; the last complete event is `UNC_CHA_TOR_INSERTS.IA_MISS_CRD`.
- All complete objects have `BriefDescription`, `Counter`, `EventName`, `PerPkg`, and `Unit`.
- `EventCode` appears on 488 complete objects. `UNC_CHA_CLOCKTICKS` omits `EventCode`, so `jevents.py` will default its event code contribution to zero.
- `UMask` appears on 442 complete objects. Missing `UMask` is used for events whose selector is fully implied by the event code or by additional hardware filtering, such as clockticks, some LLC lookup filters, some pipe reject selectors, high-numbered memory-controller read-credit selectors, and some TOR insert aliases.
- `PublicDescription` appears on 441 complete objects. Several terse or deprecated aliases rely only on `BriefDescription`.
- `Experimental: "1"` appears on 464 complete objects. The 25 complete objects without that marker include stable or less experimental-looking entries such as `UNC_CHA_CLOCKTICKS`, `UNC_CHA_CMS_CLOCKTICKS`, selected IMC read/write counts, `UNC_CHA_REQUESTS.READS`, `UNC_CHA_REQUESTS.WRITES`, several SF eviction states, and many TOR insert IA hit/miss selectors.
- `Deprecated: "1"` appears on seven complete objects: six `UNC_CHA_LLC_LOOKUP.*` legacy aliases and `UNC_CHA_TOR_INSERTS.DDR4`, which points users to `UNC_CHA_TOR_INSERTS.DDR`.
- Most complete events are usable on counters `0,1,2,3`; the visible exception is `UNC_CHA_RxC_OCCUPANCY.IRQ`, which lists `Counter: "0"`.

Major visible event families include:

- Agent credit events for CMS Agent 0 and Agent 1: AD/BL credit acquired and occupancy families, split between low transgress selectors `TGR0` through `TGR7` and high selectors `TGR8` through `TGR10`.
- Baseline clocks and occupancy: `UNC_CHA_CLOCKTICKS`, `UNC_CHA_CMS_CLOCKTICKS`, and `UNC_CHA_COUNTER0_OCCUPANCY`.
- Coherency and request events: `UNC_CHA_CORE_SNP`, `UNC_CHA_DIRECT_GO`, `UNC_CHA_DIRECT_GO_OPC`, `UNC_CHA_REQUESTS`, `UNC_CHA_SF_EVICTION`, `UNC_CHA_SNOOPS_SENT`, `UNC_CHA_SNOOP_RESP_LOCAL`, and `UNC_CHA_SNOOP_RSP_MISC`.
- LLC and TOR events: `UNC_CHA_LLC_LOOKUP`, `UNC_CHA_LLC_VICTIMS`, and the start of `UNC_CHA_TOR_INSERTS`.
- Mesh and ring pressure events: horizontal ring in-use counters, ring bounces, ring sink starvation, ring source throttling, RxC insert/reject/retry/occupancy families, RxR bypass/starvation/insert/occupancy families, and stall-on-no-transgress-credit families.
- Memory-controller interaction events: `UNC_CHA_BYPASS_CHA_IMC`, `UNC_CHA_IMC_READS_COUNT`, `UNC_CHA_IMC_WRITES_COUNT`, and `UNC_CHA_READ_NO_CREDITS`.
- Pipeline and distress events: `UNC_CHA_PIPE_REJECT`, `UNC_CHA_DISTRESS_ASSERTED`, `UNC_CHA_EGRESS_ORDERING`, `UNC_CHA_MISC`, and `UNC_CHA_MISC_EXTERNAL`.

## Control Flow

This chunk has no runtime branches or direct control flow. Its effective control flow is build-time and lookup-time:

1. `jevents.py` loads the JSON file as part of the x86 Snow Ridge X PMU event corpus.
2. For each event dictionary, it canonicalizes selected fields, lowercases `EventName` for internal storage, maps `Unit: "CHA"` to the perf PMU name for CHA uncore events, and records descriptions, deprecation, package scope, and selector data.
3. `EventCode`, `UMask`, and related optional fields are emitted into generated C data that perf later searches when users run commands such as `perf list` or request a named event.
4. At runtime, perf resolves event names back to PMU type and config fields, then opens the matching uncore PMU events through the kernel perf_event interface.

Because this file is declarative, wrong data does not alter Python or C control flow directly. Instead, it changes which hardware event perf programs, whether an event appears in listings, and whether metrics or user commands can resolve a named event.

## State And Data Effects

- The chunk defines immutable source data for generated perf PMU event tables.
- `EventName` is the stable user-facing selector name and is also referenced by metrics code and generated event tables. Names in this chunk are mostly `UNC_CHA_*` with suffixes for subevent selectors such as `.TGR0`, `.AD`, `.IA_MISS`, or `.BL_CRD`.
- `EventCode` and `UMask` are the core hardware-selector state. Repeated `EventCode` values with different `UMask` values intentionally form subevents under one hardware event family.
- `Counter` constrains counter placement. Nearly all visible events can use CHA counters 0-3, while the single-counter occupancy case documents a real hardware limitation.
- `PerPkg: "1"` marks package-level uncore accounting. Consumers and metric expressions must aggregate across packages and CHA instances carefully.
- `Experimental` and `Deprecated` influence presentation and filtering in perf's generated metadata; they are semantic flags, not hardware selector bits.
- Missing fields are meaningful. A missing `PublicDescription` reduces help text, a missing `UMask` can indicate an event-code-only selector or a filter-only alias, and a missing `EventCode` defaults to zero in `jevents.py`.

## Dependencies

- Build-time consumer: `sources/linux/tools/perf/pmu-events/jevents.py` parses these JSON dictionaries and emits generated C event tables.
- Runtime users: perf commands consume the generated tables through `pmu-events` support and match names such as `UNC_CHA_TOR_INSERTS.IA_MISS`.
- Metrics dependencies: `sources/linux/tools/perf/pmu-events/intel_metrics.py` and architecture metric JSON files reference several CHA names also visible here, including `UNC_CHA_CLOCKTICKS`, `UNC_CHA_REQUESTS.*`, and `UNC_CHA_TOR_INSERTS.*`.
- Hardware dependency: the data is specific to Snow Ridge X uncore CHA PMUs. Correctness depends on Intel's event encodings for this platform, including CHA unit naming, event codes, umasks, counter restrictions, package scope, and deprecation mappings.
- Neighbor files in `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/` provide the rest of the platform PMU catalog, including core, memory, I/O, interconnect, power, and other uncore event groups.

## Risks And Invariants

- The line range is not JSON-complete. Any chunk-local parser must either stop at the last complete object on line 5266 or merge with the next chunk before validating the full file.
- Event names are API surface. Renaming a visible `UNC_CHA_*` event can break user command lines, generated metric expressions, and compatibility with documentation.
- Event-code and umask combinations must remain exact. Many families intentionally reuse one `EventCode` with different `UMask` values; treating duplicate event codes as conflicts would be wrong.
- Missing `UMask` is not automatically invalid. Several visible events omit it by design, so validation should distinguish schema permissiveness from actual missing selector data.
- Missing `EventCode` on `UNC_CHA_CLOCKTICKS` relies on `jevents.py` defaulting absent event codes to zero. A stricter schema or generator change could alter how that event is emitted.
- Deprecated entries must remain visible enough to guide users. Removing them without preserving aliases or replacement descriptions would reduce compatibility.
- Counter restrictions are part of the hardware contract. Changing `UNC_CHA_RxC_OCCUPANCY.IRQ` from counter 0 only to counters 0-3 would make perf accept placements the hardware may not support.
- `PerPkg: "1"` matters for aggregation. Metrics using `source_count`, package count, or CHA instance count can be skewed if package-scoped uncore events are converted to core-like events.
- Some descriptions contain typos or terse wording inherited from source data. Cleaning text can accidentally change documented meanings, especially where similar event families differ only by AD/AK/AKC/BL/IV, credited/uncredited, hit/miss, or local/remote qualifiers.

## Unresolved Cross-Chunk References

- The object beginning at line 5267 for `UNC_CHA_TOR_INSERTS.IA_MISS_CRD_PREF` continues beyond line 5273; its remaining fields, closing brace, and comma are outside this chunk.
- The rest of `UNC_CHA_TOR_INSERTS` after `IA_MISS_CRD` is outside this chunk, including additional IA miss selectors and later TOR insert subevents.
- The full file continues through line 8543, so this report cannot verify the closing top-level array or later event families.
- Full generated output cannot be checked from this chunk alone because `jevents.py` processes whole JSON files and platform directories.
- Hardware meaning for selector encodings such as high-bit `UMask` values in `UNC_CHA_LLC_LOOKUP.*` and `UNC_CHA_TOR_INSERTS.*` depends on external Snow Ridge X PMU documentation and later consumer logic not present in this JSON slice.
