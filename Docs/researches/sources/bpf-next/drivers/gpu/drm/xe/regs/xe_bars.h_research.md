# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_bars.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_bars.h`
Defines PCI BAR indices used by xe: `GTTMMADR_BAR`, `LMEM_BAR`, and `VF_LMEM_BAR`. It is simple but ABI-relevant because other code derives MMIO/VRAM addresses from these constants. Risk is low unless platform BAR layouts diverge.
