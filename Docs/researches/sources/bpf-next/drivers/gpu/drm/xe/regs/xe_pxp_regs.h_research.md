# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_pxp_regs.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_pxp_regs.h`
- Purpose: media-GT PXP/KCR control/status register definitions.
- Important symbols: `KCR_INIT`, `KCR_SIP`, `KCR_GLOBAL_TERMINATE`, and `KCR_INIT_ALLOW_DISPLAY_ME_WRITES`.
- Dependencies: includes `regs/xe_regs.h`.
- Integration role: used by protected-content/session-management code where media GT exists.
- Risks: header explicitly says registers are only valid on platforms with media GT; misuse on main-GT-only platforms would be a bug.
- Study notes: extremely small surface area; focus on enable, session-in-play bitmap, and terminate register.
