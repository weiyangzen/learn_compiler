# Research: sources/bpf-next/kernel/trace/rv/reactor_printk.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/reactor_printk.c`
Purpose/integration: registers a `printk` reactor that logs RV exceptions without stopping the system.  
Symbols/config/deps: `rv_printk_reaction()` calls `vprintk_deferred()`; module just registers/unregisters the reactor.  
Risks/study notes: deferred printk avoids some recursion/latency concerns versus direct printk, but high-frequency violations can still flood logs.
