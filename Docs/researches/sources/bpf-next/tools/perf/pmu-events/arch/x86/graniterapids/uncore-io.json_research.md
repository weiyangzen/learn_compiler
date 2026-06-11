# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-io.json

Source group: `group-004488-e2e8bdb0b80a`
Grouped report: `Docs/researches/groups/group-004488-e2e8bdb0b80a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-io.json`
- Purpose: Granite Rapids integrated I/O (`IIO`) PMU definitions for PCIe/device traffic, completion buffers, peer/device/DRAM request flows, IOMMU activity, page-walk tracker, and outbound queue occupancy.
- Important schema/symbols: beyond `EventCode`/`UMask`, this file heavily uses `PortMask` and `FCMask`; many events have `ALL_PARTS` plus `PART0`-`PART7` variants encoding per-port or per-stack slices.
- Notable content groups: completion-buffer inserts/occupancy (`UNC_IIO_COMP_BUF_*`), CPU-to-device and device-to-CPU data/transaction flows (`*_REQ_BY_CPU`, `*_REQ_OF_CPU`, `*_TXN_*`), IOMMU caches/lookups/fills (`UNC_IIO_IOMMU0..3`), outstanding-request queues, and target classification via `UNC_IIO_NUM_REQ_OF_CPU_BY_TGT.*`.
- Dependencies/integration role: this is perf PMU metadata for the `IIO` unit; perf can expose symbolic events with stack/port masks instead of requiring raw event programming.
- Risks: directionality is easy to misread because `BY_CPU` vs `OF_CPU` names are subtle; counters are constrained differently by family (`0,1`, `2,3`, or all four); one deprecated alias has a misspelling (`OUSTANDING`), and several descriptions are placeholders (`"-"`), so name/encoding are more reliable than prose.
- Study notes: compare `EventCode` together with `PortMask`/`FCMask`, not `EventCode` alone; the `ALL_PARTS` forms are aggregate masks, while `PARTn` entries expose individual slices; occupancy events usually live on restricted counters and should not be mixed conceptually with transaction-count events.
