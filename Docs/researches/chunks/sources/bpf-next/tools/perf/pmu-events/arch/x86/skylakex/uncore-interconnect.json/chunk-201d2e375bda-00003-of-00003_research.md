## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`

Partial JSON view of Skylake-X uncore interconnect PMU event definitions for `perf` tooling. This chunk contains data records mapping user-facing `EventName` strings to hardware event selectors: `EventCode`, optional `UMask`, eligible `Counter` set, `Unit`, and flags such as `PerPkg`, `Experimental`, and `Deprecated`.

Important visible units are `M3UPI`, `M2M`, `UPI`, and `UBOX`. Major event families include M3UPI VN0/VN1 credit use and no-credit cycles; UPI clock ticks, direct attempts, flow queue and bypass blockage, Rx/Tx power-state cycles, Rx/Tx header match filters, flit counts, CRC/LLR retry signals, Rx/Tx buffer insert/occupancy events, VNA credit return events; and UBOX fixed clock, event-message, lock, DRNG, PHOLD, and RACU request events.

Key configuration fields are string-encoded numeric values such as `"EventCode": "0x5E"` and `"UMask": "0x10"`, plus counter masks like `"Counter": "0,1,2,3"` or `"Counter": "FIXED"`. `PerPkg: "1"` marks package-scoped uncore events throughout the visible chunk. `Deprecated: "1"` entries preserve older event names while pointing users toward replacements in `BriefDescription`.

Integration role is ABI/tooling-relevant: event names such as `UNC_UPI_TxL_FLITS.ALL_DATA` and `UNC_U_CLOCKTICKS` are stable symbolic handles that perf can expose while programming low-level uncore PMU encodings. The `Deprecated` aliases are especially compatibility-sensitive because scripts may still reference old names.

Risks and study notes:
- The chunk begins mid-object, so JSON validity and full context depend on earlier bytes.
- Several descriptions appear copy/paste-heavy and potentially inconsistent: for example some `EventName` suffixes like `.NCB`, `.NCS`, and `.WB` have descriptions mentioning different message classes.
- Many events are marked `Experimental`, so consumers should avoid treating all definitions as equally stable.
- Header/flit events use composable masks; study `UMask` bits carefully before combining or comparing derived metrics.
- Buffer allocation/occupancy events are intended to be paired for latency/queueing analysis, per their descriptions.
