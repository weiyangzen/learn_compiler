# Research: sources/bpf-next/arch/sh/include/asm/irq.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/irq.h`
- Purpose/key symbols: SH IRQ dispatch surface: `NO_IRQ_IGNORE`, machine-vector demux, `make_imask_irq`, `init_IRQ`, `do_IRQ`, irq-stack hooks, and optional balancing hooks.
- Dependencies/integration/risks: Integrates generic IRQ code with `sh_mv.mv_irq_demux` and optional CPU-local irq stacks/balancing. Risk is that `irq_demux()` behavior is platform-provided and can suppress dispatch entirely with `NO_IRQ_IGNORE`.
