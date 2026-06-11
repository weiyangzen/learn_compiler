# Research: sources/bpf-next/kernel/trace/rv/reactor_panic.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/reactor_panic.c`
Purpose/integration: registers a reactor named `panic` that panics the kernel on RV exceptions.  
Symbols/config/deps: `rv_panic_reaction()` forwards to `vpanic()`, and `rv_panic` is registered/unregistered at module init/exit.  
Risks/study notes: this is intentionally destructive; useful for fail-stop deployments but dangerous in exploratory testing.
