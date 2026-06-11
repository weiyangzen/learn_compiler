# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/priv.h

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/priv.h`
Private SEC2 declarations: defines `nvkm_sec2_func` (falcon ops, unit IDs, interrupt vector hook, interrupt handler, init-message parser), `nvkm_sec2_fwif`, and shared constructors/helpers exported across generation files. It is the ABI boundary inside the SEC2 subtree; mismatched function tables or firmware loaders would break startup.
