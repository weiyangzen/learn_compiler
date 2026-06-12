# Chunk Research: chunk_dccf71e74e13_0002

Source: `sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cache.json`
Line range: 5337-7315

## Scope and Structure

This chunk covers the tail of the Sapphire Rapids uncore-cache PMU event table for the CHA unit. It starts at line 5337, which is the final `"Unit": "CHA"` field of the preceding `UNC_CHA_TOR_INSERTS.PMM` object, then contains complete JSON objects from `UNC_CHA_TOR_INSERTS.PREMORPH_OPC` through `UNC_CHA_XPT_PREF.SENT1`, and ends with the closing `]` of the file.

The file is a JSON array of perf event descriptor objects consumed by Linux perf's pmu-events tooling. There is no executable code in this chunk, but each object acts as an API record for perf event aliases. The JSON validates as a complete file.

## APIs and Data Contracts

Each complete event object in this range uses the perf PMU event-map schema:

- `EventName`: user-facing perf alias, for example `UNC_CHA_TOR_OCCUPANCY.IA_MISS_DRD_REMOTE`.
- `EventCode`: raw event selector value. This chunk uses `0x35`, `0x36`, `0x56`, `0x5a`, and `0x6f`.
- `UMask`: optional subevent selector. Several opcode/target qualifier entries omit `UMask`, apparently because the value is supplied through extended umask or external filtering semantics.
- `Counter`: hardware counters that may count the event. TOR occupancy entries generally use counter `0`; tail events such as inserts, WbPushMtoI, write-credit stalls, and XPT prefetches use `0,1,2,3`.
- `Unit`: always `CHA` in this chunk.
- `PerPkg`: always `1`, so these are modeled as package-scoped uncore events.
- `Experimental`: present on most objects, but not every TOR occupancy entry. Consumers must not assume the key is always present.
- `BriefDescription` and `PublicDescription`: documentation strings shown to perf users.

## Event Families

Lines 5340-5429 complete the `UNC_CHA_TOR_INSERTS` family for event code `0x35`. These count successful inserts into the table of requests (TOR), with qualifiers for premorphed opcode matching, PRQ IOSF/non-IOSF, remote targets, all remote traffic, remote snoops, RRQ, snoops from remote, and WBQ.

Lines 5437-7159 define `UNC_CHA_TOR_OCCUPANCY` for event code `0x36`. These accumulate, on each cycle, the number of valid TOR entries matching the given subevent. The family covers broad all/hit/miss selectors; local IA traffic; local IO traffic; opcode-specific IA and IO requests; local vs remote home/target variants; DDR/PMM/CXL accelerator memory variants; and aggregate selectors such as local target, remote target, PRQ, RRQ, WBQ, IPQ, IRQ, ISOC, MMIO, MMCFG, NearMem, NonCoherent, NotNearMem, and opcode/premorphed-opcode matching.

Lines 7162-7181 define `UNC_CHA_WB_PUSH_MTOI` for event code `0x56`, distinguishing WbPushMtoI requests pushed to LLC (`UMask 0x1`) from those pushed to memory (`UMask 0x2`).

Lines 7184-7247 define `UNC_CHA_WRITE_NO_CREDITS` for event code `0x5a`, one subevent per memory controller `MC0` through `MC5`, with masks `0x1`, `0x2`, `0x4`, `0x8`, `0x10`, and `0x20`. These count times when the CHA cannot send writes into the iMC because write credits are unavailable.

Lines 7250-7314 define `UNC_CHA_XPT_PREF` for event code `0x6f`. The six subevents distinguish sent prefetches on channel/path `0?` or `1?`, and drops caused by AD CMS write-port conflict or missing XPT AD egress credits.

## Control Flow and State

There is no imperative control flow here. Runtime behavior is driven by perf's event resolution pipeline: perf loads the JSON event table for the Sapphire Rapids x86 architecture, maps `EventName` aliases to raw PMU encodings, and programs the CHA uncore PMU counters using `EventCode`, `UMask`, unit, package scope, and counter constraints.

The effective state encoded by this chunk is:

- CHA TOR insert and occupancy selector state, including source type, target locality, hit/miss state, memory technology, and opcode class.
- Package-level aggregation state via `PerPkg`.
- Hardware counter availability via `Counter`.
- Experimental status for events where `Experimental` is present.
- The closing JSON array state at line 7315; this chunk terminates the source file.

## Dependencies

This data depends on the Linux perf pmu-events parser accepting the x86 JSON event schema and the Sapphire Rapids uncore CHA PMU exposing the documented event selectors. Consumers also depend on perf's handling of extended umask values: many TOR occupancy masks are wider than a simple 8-bit mask, for example CXL-related selectors using values such as `0x10c8178201`.

Semantic dependencies are hardware-specific. Terms such as TOR, CHA, LLC, snoop filter, IA core, IO device, iMC, CXL accelerator memory, DDR, PMM, NearMem, PRQ, RRQ, WBQ, IPQ, ItoM, DRd, CRd, RFO, WCiL, WCiLF, and WbMtoI are not defined in this chunk and require processor PMU documentation or earlier file/report context.

## Risks and Edge Cases

- The chunk begins inside the prior JSON object. Line 5337 belongs to `UNC_CHA_TOR_INSERTS.PMM`, whose object starts at line 5329 outside this range.
- Some entries omit `UMask`, including opcode-match and broad target/memory selectors. Any tooling that assumes every event has `UMask` would mishandle valid records.
- Some `UMask` values exceed traditional 8-bit masks and appear to encode extended qualifiers. Truncating or parsing them into too-small integer widths would corrupt event selection.
- Several `BriefDescription` fields are placeholders or bare event names, especially some `_CXL_ACC_LOCAL` variants.
- Some descriptions contain odd or ambiguous text, such as trailing `T`, repeated clauses, `PM Access` for a PMM event, and `on 0?` / `on 1?` for XPT prefetch paths.
- `Experimental` is inconsistent across entries. Missing `Experimental` should not be interpreted as missing event metadata.
- The IA/IO occupancy aliases are highly similar. Mis-copying one opcode/locality/memory qualifier would create plausible but wrong perf aliases.

## Unresolved Cross-Chunk References

- `UNC_CHA_TOR_INSERTS.PMM` is only partially visible in this chunk; its opening fields are in the previous chunk.
- Earlier `UNC_CHA_TOR_INSERTS` entries before `PREMORPH_OPC` are outside this chunk and are needed to describe the full insert family.
- The source file's opening array and earlier CHA uncore-cache event families are outside this range.
- The meaning of omitted `UMask` values and extended umask opcode-match fields needs corroboration from adjacent chunks or external Sapphire Rapids PMU documentation.
- Final merged reporting should reconcile duplicated or near-duplicated aliases such as `REM_SNPS` and `SNPS_FROM_REM`, and verify whether the description text differences are intentional.
