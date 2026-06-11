# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/uoutp.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/uoutp.c`
Large userspace method dispatcher for output objects, covering acquire/release/inherit, detect/EDID, backlight, LVDS flags, HDMI/infoframes/HDA ELD, and DP AUX/training/SST/MST control. It gates most hardware-affecting calls behind `disp->super.mutex`, splits no-acquire vs acquired-only methods, and writes into `nvkm_outp` runtime state for later training/programming. Dependencies include DP/head/IOR internals and NVIF output method structs; integration role is the main userspace control plane for modeset-adjacent output operations. Risks are high around lock ordering and state validity: many methods assume `outp->ior` and the relevant per-output/per-ior function pointers are already correctly established.
