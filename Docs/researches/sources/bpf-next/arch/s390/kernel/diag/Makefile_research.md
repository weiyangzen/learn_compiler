# Research: sources/bpf-next/arch/s390/kernel/diag/Makefile

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/diag/Makefile`
- Build list for the diagnose subsystem: `diag_misc.o`, `diag324.o`, `diag.o`, and `diag310.o`.
- Integration note: this isolates generic DIAG accounting/wrappers from newer `/dev/diag` ioctl providers for 0x310 and 0x324.
