# Research: sources/bpf-next/arch/s390/include/asm/cpu_mf.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/cpu_mf.h`
Purpose/role: s390 CPU-measurement facility interface covering counter availability checks, metadata structures, sampling-control blocks, sample-entry formats, and wrappers for instructions like `qctri`, `lcctl`, `ecctr`, `stcctm`, `qsi`, and `lsctl`. It also defines many interrupt/status bits and sample/trailer layouts.

Dependencies/integration: depends on facility probing, exception-table fixups, condition-code helpers, and KMSAN unpoisoning. Risks/study notes: packed on-wire structures mirror architected formats closely, several wrappers return `-EINVAL` on either exceptions or nonzero condition codes, and `stcctm()` deliberately unpoisons the entire requested range because partial-completion detail is not exposed.
