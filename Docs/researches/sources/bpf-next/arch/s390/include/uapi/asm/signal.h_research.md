# Research: sources/bpf-next/arch/s390/include/uapi/asm/signal.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/signal.h`
Exports signal numbers, `sigaction`, altstack type, and s390-specific signal constants like `SA_RESTORER`. The comments explicitly call out historical 31-bit/64-bit sigaction mismatch issues, making compatibility history part of the study note.
