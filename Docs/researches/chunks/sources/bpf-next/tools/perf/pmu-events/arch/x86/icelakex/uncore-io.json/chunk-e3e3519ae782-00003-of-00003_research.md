## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json`

This chunk is the tail of a JSON PMU event table for Ice Lake Xeon uncore I/O events, specifically `M2PCIe` vertical ring utilization counters. It defines perf event metadata consumed by perf’s PMU event machinery rather than executable logic.

Important event families visible here:

- `UNC_M2P_VERT_RING_AD_IN_USE.*`
  - `EventCode`: `0xb0`
  - Variants: `DN_EVEN`, `DN_ODD`, `UP_EVEN`, `UP_ODD`
- `UNC_M2P_VERT_RING_AK_IN_USE.*`
  - `EventCode`: `0xb1`
- `UNC_M2P_VERT_RING_BL_IN_USE.*`
  - `EventCode`: `0xb2`
- `UNC_M2P_VERT_RING_IV_IN_USE.*`
  - `EventCode`: `0xb3`
  - Variants shown: `DN`, `UP`
- `UNC_M2P_VERT_RING_AKC_IN_USE.*`
  - `EventCode`: `0xb4`
- `UNC_M2P_VERT_RING_TGC_IN_USE.*`
  - `EventCode`: `0xb5`

Common configuration fields:

- `Counter`: `"0,1,2,3"` allows these events on counters 0 through 3.
- `Experimental`: `"1"` marks all visible events as experimental.
- `PerPkg`: `"1"` scopes the events per package.
- `Unit`: `"M2PCIe"` ties the events to the M2PCIe uncore PMU unit.
- `UMask` encodes directional/sub-ring selection:
  - `0x1`: `UP_EVEN` or `UP`
  - `0x2`: `UP_ODD`
  - `0x4`: `DN_EVEN` or `DN`
  - `0x8`: `DN_ODD`

The descriptions define ring-use cycle counters: they count cycles where a vertical ring is in use at a ring stop, including packets passing by or being sunk, but excluding packets sent from the ring stop. Most families model two directional rings split by up/down and even/odd routing. The `IV` family is different in this chunk: descriptions say there is only one IV ring and suggest combining up/down selections when monitoring even or odd behavior, though only `UP` and `DN` entries are visible here.

Dependencies are schema-level: consumers must understand perf PMU event JSON fields such as `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, and description fields. There are no code imports or runtime dependencies in the chunk itself.

Integration role: this data lets `perf list` and related perf tooling expose named Ice Lake Xeon uncore M2PCIe ring events and translate user-facing event names into event code plus umask encodings.

Risks and gotchas:

- Several `PublicDescription` strings appear copy-derived and contain wording artifacts, e.g. missing spaces after periods and references like “JKT” or “in --”, which may confuse users but likely do not affect parsing.
- The repeated descriptions are long and highly similar, increasing maintenance risk if one event family has different semantics.
- Because all visible events are marked experimental, users should treat measurements as potentially less stable or less validated.
- The chunk starts mid-object context and ends the JSON array, so validity of the full file cannot be established from this partial view alone.

Study notes: understand the naming convention as `UNC_M2P_VERT_RING_<ring>_IN_USE.<direction_variant>`, then map each ring family to its `EventCode` and each variant to its `UMask`. The main semantic distinction is which vertical ring protocol is being measured: `AD`, `AK`, `BL`, `IV`, `AKC`, or `TGC`.
