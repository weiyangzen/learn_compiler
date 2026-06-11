# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/pri_nv_xal_ep.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/pri_nv_xal_ep.h`
Tiny helper header for GH100 XAL endpoint BAR0 windowing with a base shift, base field, and register offset. It likely supports BAR remapping logic in PCIe endpoint code; the main risk is misunderstanding whether `BASE` is stored shifted or raw, though the explicit `*_SHIFT` constant signals the packing rule.
