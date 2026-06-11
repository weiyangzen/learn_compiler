# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_kms.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_kms.c`
- Purpose: Core MDP4 KMS bring-up, modeset topology construction, power/clock gating, MMU setup, platform probe, and KMS function table wiring.
- Important symbols: `mdp4_hw_init()` applies baseline register programming based on revision/clock; `modeset_init()` constructs fixed plane/CRTC/interface topology; `mdp4_kms_init()` validates HW revision, enables runtime PM, shuts down bootloader display paths, initializes VM, modeset objects, blank cursor BO, and mode limits; `kms_funcs` advertises IRQ/commit/wait/destroy hooks.
- Dependencies/integration: Central integration point for DRM device, `msm_kms`, MMU/VM, HDMI/DSI/LVDS modeset helpers, clocks/regulator, and platform driver registration.
- Risks: many paths are fixed-function and conservative (`DMA_P`/`DMA_E` only, max mode 2048x2048, TODO flush path); `mdp4_enable()`/`mdp4_disable()` ignore clock API return values; global topology comments show the design is intentionally inflexible.
- Study notes: Good file for understanding the MDP4 display architecture exposed upstream: two CRTCs, fixed RGB/VG plane usage, and mutually exclusive LVDS/DSI on the primary path.
