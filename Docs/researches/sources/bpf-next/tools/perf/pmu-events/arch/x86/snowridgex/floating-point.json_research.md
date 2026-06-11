# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/floating-point.json

Source group: `group-004529-26147fa07ce9`
Grouped report: `Docs/researches/groups/group-004529-26147fa07ce9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/floating-point.json`
This file defines a small Snow Ridge floating-point PMU subset focused on divide activity and FP assists. It is a narrow, execution-side catalog rather than a broad FP taxonomy.

Important symbols/configuration:
- `CYCLES_DIV_BUSY.FPDIV` counts divider busy cycles via `EventCode: 0xcd`, `UMask: 0x2`.
- `MACHINE_CLEARS.FP_ASSIST` counts retired FP operations requiring microcode assist via `EventCode: 0xc3`, `UMask: 0x4`.
- `UOPS_RETIRED.FPDIV` is PEBS-capable (`PEBS: "1"`) and counts retired FP divide uops using `EventCode: 0xc2`, `UMask: 0x8`.

Dependencies/integration role:
- Loaded by perf as part of Snow Ridge core PMU event definitions.
- Complements general execution analysis by distinguishing divider utilization from actual retired divide throughput and from costly FP assists.

Risks:
- `CYCLES_DIV_BUSY.FPDIV` does not imply stalls; treating it as stall time would overstate impact.
- `MACHINE_CLEARS.FP_ASSIST` is not a count of FP instructions or uops, only microcode-assist incidents.
- The file is minimal, so users may overgeneralize from these few counters.

Study notes:
- The useful pairing is divider occupancy (`CYCLES_DIV_BUSY`) against retired divides (`UOPS_RETIRED.FPDIV`) to infer throughput pressure.
- `FP_ASSIST` is the anomaly/debug counter in this set.
