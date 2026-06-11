# Research: sources/bpf-next/arch/arm64/lib/delay.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/delay.c`
Busy-wait delay implementation built on the architectural virtual counter, with optional WFxT-assisted waiting and event-stream-assisted `wfe()` reduction before falling back to `cpu_relax()`. Key symbols are `__delay_cycles()`, `__delay()`, `__const_udelay()`, `__udelay()`, and `__ndelay()`. Integration is generic kernel timing; the notable design point is forcing `CNTVCT_EL0` to match KVM/WFxT expectations.
