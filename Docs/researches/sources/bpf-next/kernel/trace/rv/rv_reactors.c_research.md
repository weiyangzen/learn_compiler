# Research: sources/bpf-next/kernel/trace/rv/rv_reactors.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/rv_reactors.c`
Purpose/integration: reactor registry and tracefs UI for selecting per-monitor reactions and globally toggling reactions.  
Symbols/config/deps: manages `rv_reactors_list`, `available_reactors`, per-monitor `reactors` file, `reacting_on`, built-in `nop` reactor, and exported APIs `rv_register_reactor()`, `rv_unregister_reactor()`, `reactor_populate_monitor()`, `rv_react()`. `monitor_swap_reactors()` temporarily disables enabled monitors while replacing reactors.  
Risks/study notes: container reactor changes apply to children and may re-enable children that were previously off; memory-ordering via `smp_rmb()/smp_wmb()` protects concurrent readers of `reacting_on`; `rv_react()` uses a custom lockdep map to annotate reaction context.
