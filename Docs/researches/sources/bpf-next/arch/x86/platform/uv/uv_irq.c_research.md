# Research: sources/bpf-next/arch/x86/platform/uv/uv_irq.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/uv/uv_irq.c`
Implements a UV-specific IRQ domain on top of the x86 vector domain, programming per-interrupt hub MMRs to steer MSI-like interrupts to chosen CPUs. Important pieces are `struct uv_irq_2_mmr_pnode`, `uv_program_mmr()`, domain alloc/free/activate hooks, and exported `uv_setup_irq()`/`uv_teardown_irq()`. Visible risk: `uv_domain_deactivate()` computes a masked route entry locally but then calls `uv_program_mmr()`, which rebuilds an unmasked entry from `irq_cfg`; the intended masking effect is not actually applied in this file.
