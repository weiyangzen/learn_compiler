# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/other.json

Source group: `group-004515-fda8596730cb`
Grouped report: `Docs/researches/groups/group-004515-fda8596730cb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/other.json`
Purpose: small Rocket Lake PMU event table for power-license state tracking and a pair of offcore-response/OCR events that do not fit the main pipeline or memory taxonomies.

Important symbols/configuration:
- `CORE_POWER.LVL0_TURBO_LICENSE`, `LVL1`, `LVL2` all share `EventCode 0x28` and differ by `UMask` (`0x7`, `0x18`, `0x20`), encoding the core’s current AVX/turbo power license level.
- `OCR.OTHER.ANY_RESPONSE` and `OCR.STREAMING_WR.ANY_RESPONSE` use split `EventCode` values (`0xB7, 0xBB`) plus `MSRIndex`/`MSRValue` programming (`0x1a6,0x1a7`) to select an offcore response filter.
- All entries are limited to programmable counters `0,1,2,3`; `SampleAfterValue` is provided for perf sampling defaults.

Dependencies/integration role:
- `rkl-metrics.json` directly consumes the `CORE_POWER.*` events for power-license utilization metrics and `OCR.STREAMING_WR.ANY_RESPONSE` for `tma_streaming_stores`.
- The OCR entries are also ABI-relevant because they require extra MSR filter state, not just event select/umask.

Risks:
- OCR events are easy to misuse because correct counting depends on the paired MSR filter values being programmed consistently with the event.
- Counter availability is narrower than many core events, so grouping may fail under multiplexing-heavy profiles.
- License-level events reflect power-delivery state, not instruction counts, so they should not be read as direct opcode mix metrics.

Study notes:
- The three `CORE_POWER` levels are the bridge between ISA mix and turbo clipping behavior.
- The OCR entries are worth reading together with any offcore-response handling code because the JSON alone only exposes the selector/filter values.
