# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/firmware.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/firmware.json`
Purpose: vendor-local exposure of standard RISC-V SBI firmware events for Andes AX45. The only symbol is `ArchStdEvent`, and every entry names a shared firmware event such as `FW_MISALIGNED_LOAD` or `FW_FENCE_I_SENT`. Integration depends on the shared RISC-V SBI firmware definitions elsewhere in the tree to supply real config encodings. Risks/study notes: this file is an alias list, so correctness is entirely in the shared event-name contract rather than local codes.
