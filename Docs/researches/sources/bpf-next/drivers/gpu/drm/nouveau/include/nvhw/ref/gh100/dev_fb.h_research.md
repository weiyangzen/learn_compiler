# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_fb.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_fb.h`
Very small GH100 framebuffer-hub header defining flush address registers and the shared shift constant `NV_PFB_NISO_FLUSH_SYSMEM_ADDR_SHIFT`. It is likely used anywhere flush addresses are formed from page-aligned values; risk is subtle if callers forget the shift/mask convention and program raw byte addresses incorrectly.
