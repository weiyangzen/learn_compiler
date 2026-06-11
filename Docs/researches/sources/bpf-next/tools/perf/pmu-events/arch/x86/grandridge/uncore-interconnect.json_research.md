# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-interconnect.json

Source group: `group-004485-f9b06812c13c`
Grouped report: `Docs/researches/groups/group-004485-f9b06812c13c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-interconnect.json`
- Purpose: Defines Grand Ridge interconnect-side uncore events for `B2CMI`, `IRP`, and `UBOX`, focusing on mesh-to-memory traffic, tracker/prefetch CAM state, snoop responses, IRP queueing, and UBOX message receive.
- Important symbols/config: `UNC_B2CMI_IMC_READS.*` and `UNC_B2CMI_IMC_WRITES.*` expose memory-side request classes; `UNC_I_*` covers IRP clocking, FAF occupancy, misc timeout/lost-forward signals, and snoop response buckets; `UNC_U_EVENT_MSG.MSI_RCVD` is limited to `Counter: "0,1"` on `UBOX`.
- Dependencies/integration: Consumed alongside other Grand Ridge uncore JSONs, with unit names mapping to different PMU devices. Counter limits and per-unit event families are critical for perf event scheduling.
- Risks/study notes: Coverage is narrower than the cache file and some events are marked `Experimental`. A few descriptions are terse or channel-specific (`CH0` only), so users need to confirm whether missing channels are intentionally unsupported or just absent from this subset.
