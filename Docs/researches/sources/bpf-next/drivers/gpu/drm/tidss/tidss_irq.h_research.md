# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_irq.h

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_irq.h`
- Purpose: packed IRQ namespace for DISPC sources.
- Important symbols/config: macros such as `DSS_IRQ_VP_FRAME_DONE(ch)`, `DSS_IRQ_VP_SYNC_LOST(ch)`, `DSS_IRQ_PLANE_FIFO_UNDERFLOW(plane)`, plus `DSS_IRQ_VP_MASK()` and `DSS_IRQ_PLANE_MASK()` define the driver’s synthetic IRQ bit layout.
- Dependencies/integration: both the DISPC backend and IRQ handler depend on this packed representation to translate per-register status into one `dispc_irq_t`.
- Risks/study notes: comments document the bit assignment contract; changing `TIDSS_MAX_PORTS` would implicitly move plane-bit numbering.
