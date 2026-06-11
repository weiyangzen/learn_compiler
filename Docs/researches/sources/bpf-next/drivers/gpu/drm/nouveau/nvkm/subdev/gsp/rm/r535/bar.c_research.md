# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/bar.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/bar.c`
- Purpose: BAR1/BAR2 management shim for RM-managed GPUs, wrapping `gf100_bar`.
- Important symbols: `r535_bar_flush()`, BAR1/2 init/fini no-wait hooks, `r535_bar_bar2_update_pde()` RPC, and `r535_bar_new_()` which ioremaps BAR2 physical mode and installs custom funcs.
- Dependencies/integration: depends on GF100 BAR/VMM internals, GSP RM BAR metadata, and direct memory mappings to keep CPU/GPU address translation coherent under RM ownership.
- Risks/study notes: several paths only `WARN_ON` on failure; BAR wait hooks are empty; resource lifetime spans ioremap, wrapped VRAM pages, and VMM replacement.
