# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gb100/dev_hshub_base.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gb100/dev_hshub_base.h`
Reference register definitions for GB100 HSHUB address windows, primarily PCIe/system-memory flush addresses in low/high halves plus an engine-group variant. It is pure register metadata for MMIO users, likely combined with `DRF`/`NVIF_*32` helpers; main risk is mixing base-relative region macros with absolute addresses or ignoring the documented address masks.
