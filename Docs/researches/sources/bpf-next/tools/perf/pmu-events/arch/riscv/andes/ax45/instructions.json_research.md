# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/instructions.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/instructions.json`
Purpose: AX45 retired-instruction and execution-class event catalog. Important symbols are sequential-ish `EventCode` values and fine-grained `EventName`s covering integer, control-flow, floating-point, and packed/extension-like categories such as `ex9_inst` and `retired_ops`. Integration role is to let perf expose AX45 instruction-mix counters under stable names. Risks/study notes: event naming is concise but vendor-specific, so readers should not assume generic RISC-V meaning for items like `ex9_inst`; there is no local schema explaining whether codes are raw selectors or pre-shifted encodings.
