# Research: sources/bpf-next/arch/s390/include/asm/trace/ap.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/trace/ap.h`
Tracepoint definitions for AP queue enqueue/dequeue events. It uses one event class for `s390_ap_nqap` and `s390_ap_dqap`; integration is performance tracing at the firmware queue boundary with `card`, `dom`, `status`, and `psmid` as correlation fields.
