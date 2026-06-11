# Research: sources/bpf-next/arch/powerpc/include/asm/ipic.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ipic.h`
- Purpose: interface and register definitions for the Freescale IPIC interrupt controller.
- Important symbols: init flags `IPIC_SPREADMODE_*`, register offsets `IPIC_*`, enums `ipic_prio_grp` and `ipic_mcp_irq`, APIs `ipic_set_default_priority()`, `ipic_get_mcp_status()`, `ipic_clear_mcp_status()`, `ipic_init()`, `ipic_get_irq()`.
- Dependencies/integration: uses OF nodes and IRQ infrastructure; exposes both general IRQ dispatch and machine-check/pending status helpers.
- Risks/study notes: spread-mode init flags imply policy decisions are encoded at init time rather than per-IRQ.
