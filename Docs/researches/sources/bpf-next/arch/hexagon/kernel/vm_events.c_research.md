# Research: sources/bpf-next/arch/hexagon/kernel/vm_events.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/vm_events.c`
Purpose: register dump and IRQ top-half entry. Key items: `show_regs()` prints the full `pt_regs` including cause/mode and `arch_do_IRQ()` wraps `generic_handle_irq()` with `irq_enter/exit` and `set_irq_regs()`. Dependencies/integration: called from trap/oops code and VM interrupt vector entry. Risks/study: register printing assumes `cs0/cs1` exist in the struct even if hardware version gates them elsewhere.
