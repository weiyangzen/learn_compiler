# Research: sources/bpf-next/drivers/gpu/drm/arm/malidp_drv.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_drv.c`
Core Mali-DP DRM driver: builds mode config, custom atomic commit tail, validates AFBC framebuffer layout/size, initializes CRTC and writeback, installs DE/SE IRQs, exposes debugfs/sysfs, and handles runtime/system PM plus component binding. Important symbols are `malidp_atomic_commit_tail()`, `malidp_set_and_wait_config_valid()`, AFBC validators, `malidp_dumb_create()`, and `malidp_bind()`. Dependencies include `malidp_hw`, `malidp_mw`, DMA GEM helpers, reserved memory, and DT properties like `arm,malidp-output-port-lines`; risks are timeout-sensitive config-valid sequencing, strict DT/hardware ID matching, AFBC size math correctness, and many cleanup branches around PM/IRQ/component state.
