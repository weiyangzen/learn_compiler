# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/outp.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/outp.c`
Implements output-path ownership and routing policy between logical outputs (`nvkm_outp`) and physical output resources (`nvkm_ior`). Core logic is `nvkm_outp_acquire_or()` plus helpers for protocol/type translation, HDA-aware OR selection, boot-state inheritance, detect, and temporary OR acquisition for backlight/load-detect operations. Dependencies include connector/DP/IOR logic, GPIO/I2C, DCB output metadata, and the display lists of outputs/IORs; integration role is to arbitrate scarce ORs and synchronize routing via `nvkm_outp_route()`. Risks: selection policy mixes current armed state, identity constraints, HDA preference, and routing capability, so subtle regressions can arise when boot firmware leaves unexpected routes active.
