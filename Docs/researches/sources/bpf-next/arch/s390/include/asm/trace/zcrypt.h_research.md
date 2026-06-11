# Research: sources/bpf-next/arch/s390/include/asm/trace/zcrypt.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/trace/zcrypt.h`
Defines request/reply tracepoints for the zcrypt stack and a small symbolic type table. Correlation happens through the local request-buffer pointer and AP identifiers (`card`, `dom`, `psmid`); this is clearly performance/flow tracing rather than a detailed failure-reporting ABI.
