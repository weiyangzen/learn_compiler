# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_regs.h

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_regs.h`
- Purpose: VF-visible CN23xx register map and masks for queue control, mailbox, interrupt, and a few absolute MIO/RST addresses.
- Important symbols: VF-prefixed queue macros (`CN23XX_VF_SLI_IQ_*`, `CN23XX_VF_SLI_OQ_*`), shared packet control masks, mailbox signal offsets, and interrupt bits (`CN23XX_INTR_PO_INT/PI_INT/MBOX_INT`).
- Dependencies: used by the VF backend; shares many bit semantics with PF but different BAR-relative register layout names.
- Integration role: captures the VF hardware ABI that must align with PF-programmed resources such as `RPVF`, PF/VF numbers, and mailbox signaling.
- Risks: like the PF register header, it mixes relative BAR offsets with absolute MIO/RST addresses; misuse of access method would be easy. Several masks are duplicated from PF headers, so divergence risk exists if one side changes.
- Study notes: compare alongside `cn23xx_pf_regs.h` to see which registers are writable by VF versus PF-only.
