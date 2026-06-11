# Research: sources/bpf-next/arch/sparc/include/asm/nmi.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/nmi.h`
- Purpose: NMI/watchdog interface declarations.
- Key symbols/config: `nmi_init()`, `perfctr_irq()`, `nmi_adjust_hz()`, `nmi_active`, and start/stop watchdog helpers.
- Dependencies/integration: perf counter interrupts and NMI watchdog code consume this interface.
- Risks/study notes: declaration-only; behavior depends on platform-specific implementations.
