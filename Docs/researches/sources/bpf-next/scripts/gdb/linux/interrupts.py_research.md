# Research: sources/bpf-next/scripts/gdb/linux/interrupts.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/interrupts.py`
Implements `lx-interruptlist`, recreating `/proc/interrupts` from sparse IRQ data structures plus arch-specific extras. Key logic lives in `show_irq_desc()`, the x86/ARM formatter helpers, and `arch_show_interrupts()`, with config gating through generated constants. Dependencies include `cpus`, `mapletree`, `utils`, and the IRQ descriptor layout. Visible risks: the chained `irqaction` walk appears broken (`if action is not None: break`), so multi-handler printing is suspect, and the unsupported-arch error path references `target_arch` without defining it locally.
