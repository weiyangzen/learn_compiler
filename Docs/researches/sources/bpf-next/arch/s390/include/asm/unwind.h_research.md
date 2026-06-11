# Research: sources/bpf-next/arch/s390/include/asm/unwind.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/unwind.h`
Defines unwind state, return-address recovery through ftrace/rethook, and the public unwind API/macros. Integration is kernel stack walking for live tasks and inactive tasks; reliability/error bookkeeping is explicit, so consumers can distinguish “finished” from “unreliable”.
