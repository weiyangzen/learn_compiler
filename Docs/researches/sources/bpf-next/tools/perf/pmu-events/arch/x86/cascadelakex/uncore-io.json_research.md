# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-io.json

Source group: `group-004476-ea6a20df3401`
Grouped report: `Docs/researches/groups/group-004476-ea6a20df3401_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-io.json`
This file is a perf PMU event table for Cascade Lake X uncore IIO monitoring. It declares named `IIO` events, counter constraints, filter bits, and a few derived metrics so `perf` can expose PCIe/IIO traffic, VT-d activity, link health, and debug-bus counters with architecture-specific names.

Important structure and symbols:
- Core schema fields are `EventName`, `EventCode`, `Counter`, `UMask`, `PortMask`, `FCMask`, `PerPkg`, `Unit`, plus optional `Filter`, `MetricExpr`, `MetricName`, `ScaleUnit`, `Experimental`, and `Deprecated`.
- The file is organized around repeatable event families:
  - `UNC_IIO_DATA_REQ_OF_CPU.*` / `UNC_IIO_TXN_REQ_OF_CPU.*`: inbound requests from devices/IIO toward CPU or memory.
  - `UNC_IIO_DATA_REQ_BY_CPU.*` / `UNC_IIO_TXN_REQ_BY_CPU.*`: outbound requests initiated by CPU toward devices.
  - `UNC_IIO_COMP_BUF_*`, `UNC_IIO_CLOCKTICKS`, `UNC_IIO_SYMBOL_TIMES`, `UNC_IIO_LINK_*`, `UNC_IIO_VTD_*`, and `UNC_IIO_MASK_MATCH*`: buffer, timing, link, VT-d, and debug-bus support events.
- Partitioning is encoded by `PortMask`: `PART0`-`PART3` for PCIe lane/slot partitions and `VTD0`/`VTD1` for VT-d-specific paths. `Counter` restrictions matter: many inbound bandwidth events are only on `0,1`, outbound data events on `2,3`, while some transaction/debug events allow `0,1,2,3`.
- The two top-level `LLC_MISSES.PCIE_READ` / `LLC_MISSES.PCIE_WRITE` entries are derived metrics, not distinct hardware primitives: `MetricExpr` sums the four `MEM_READ` or `MEM_WRITE` part events and applies `ScaleUnit: 4Bytes`.

Dependencies and integration role:
- This JSON depends on perf’s PMU-events loader understanding Intel uncore schema fields and translating them into user-visible event aliases for the `cascadelakex` platform.
- It is effectively ABI/config data for tooling: event names, masks, and deprecation aliases must stay stable because scripts or perf profiles may reference them directly.
- Deprecated names such as `UNC_IIO_PAYLOAD_BYTES_IN/OUT.*` and `UNC_IIO_TXN_IN/OUT.*` are preserved as compatibility aliases that point users toward the newer `DATA_REQ_*` and `TXN_REQ_*` naming.

Risks and notable quirks:
- The file is highly repetitive and manually maintained, so copy/paste drift is a real risk. Some descriptions visibly contain typos (`brefer`) and a few repeated briefs mention `Part0` where the event name is `PART1`/`PART2`/`PART3`, which suggests documentation quality issues even if encodings are correct.
- `Experimental: "1"` appears on many entries, so consumers should treat parts of this table as less stable.
- Because many events share the same `EventCode` and differ only by `UMask`/`PortMask`/`FCMask`, any mask error would silently miscount a different traffic class.
- Counter availability is non-uniform; derived or scripted use must respect the declared `Counter` sets or perf scheduling may fail.

Study notes:
- Read the naming directionally: `OF_CPU` means device/IIO requesting from the host side; `BY_CPU` means host-side requests to devices.
- Distinguish `DATA_REQ_*` from `TXN_REQ_*`: the former models 4-byte request units, while the latter models request transactions up to cache-line size.
- When analyzing PCIe bandwidth in perf, the most practically important entries are the two `LLC_MISSES.PCIE_*` metrics plus the underlying `MEM_READ`/`MEM_WRITE` part events they expand to.
