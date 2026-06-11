# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/firmware.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/firmware.json`
Purpose: CVA6-local publication of the standard SBI firmware event set. The file only carries `ArchStdEvent` names, so its dependency is the shared RISC-V firmware catalog that assigns config values. Integration role is vendor-directory completeness rather than unique logic. Risks/study notes: any rename in the shared firmware names would silently break this mapping.
