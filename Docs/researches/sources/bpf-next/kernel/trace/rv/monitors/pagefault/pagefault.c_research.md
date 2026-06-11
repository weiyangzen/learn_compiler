# Research: sources/bpf-next/kernel/trace/rv/monitors/pagefault/pagefault.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/pagefault/pagefault.c`
Purpose/integration: per-task LTL monitor ensuring RT or DL tasks do not incur page faults; registers beneath `rv_rtapp`.  
Symbols/config/deps: `ltl_atoms_fetch()` sets `LTL_RT` via `rt_or_dl_task(task)`; `ltl_atoms_init()` clears `LTL_PAGEFAULT` on task creation; page-fault handlers pulse `LTL_PAGEFAULT` on current task for both user and kernel faults. Uses generated `pagefault.h` and `rv/ltl_monitor.h`.  
Risks/study notes: PI-boosted tasks are intentionally treated as RT-relevant, expanding coverage beyond nominal RT classes; the property is purely observational and does not distinguish benign vs problematic fault causes.
