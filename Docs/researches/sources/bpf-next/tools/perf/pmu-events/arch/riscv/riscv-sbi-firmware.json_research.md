# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/riscv-sbi-firmware.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/riscv-sbi-firmware.json`
Purpose: the shared canonical definition of RISC-V SBI firmware PMU events, with actual `ConfigCode` values and public descriptions. Important symbols are the `FW_*` event names and 64-bit config codes beginning at `0x8000000000000000`, covering misalignment traps, access traps, timer/IPI, and remote fence/hfence requests. Integration role is foundational: vendor `firmware.json` files reference these names through `ArchStdEvent`. Risks/study notes: this file is the real authority for SBI firmware encodings; any mismatch between these names and vendor alias files would break those directories.
