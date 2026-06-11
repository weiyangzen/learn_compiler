# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/outp.h

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/outp.h`
Declares `struct nvkm_outp`, the logical display output object, with shared DCB metadata plus LVDS- and DP-specific runtime state, I2C/AUX pointers, acquisition flags, and its method table `struct nvkm_outp_func`. Important configuration fields are `identity`, `acquired`, `ior`, DP link-training state (`lt`, `dpcd`, rate table), and the DP method hooks (`aux_xfer`, `train`, `drive`, MST ID management). It depends on BIOS/DCB/DP headers and is the ABI between output-specific implementations and generic uAPI wrappers. Study note: the header shows where per-output mutable state lives; many `uoutp.c` methods mutate this structure rather than hardware directly.
