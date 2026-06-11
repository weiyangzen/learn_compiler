# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_ttm.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_ttm.c`
- Purpose: initializes VRAM memory management using DRM VRAM helpers.
- Important symbols: `vbox_mm_init`.
- Dependencies/configuration: reads BAR0 base/size from PCI, installs WC mapping with `devm_arch_phys_wc_add`, then calls `drmm_vram_helper_init`.
- Integration role: provides framebuffer/BO allocation backing for the KMS layer after `vbox_hw_init` establishes the usable VRAM size.
- Risks: comments note WC setup failures are tolerated only indirectly; real fatal path is VRAM helper init.
- Study notes: helper is sized with `vbox->available_vram_size`, which already excludes guest-heap and VBVA reservations.
