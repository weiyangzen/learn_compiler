# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_kms.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_kms.c`
- Purpose: top-level MDP5 KMS bring-up, resource construction, modeset wiring, runtime PM hooks, and platform-driver probe/remove for Qualcomm MSM display.
- Important symbols: `mdp5_hw_init()` clears `REG_MDP5_DISP_INTF_SEL` and resets CTL; global atomic private-object helpers (`mdp5_get_global_state()`, duplicate/create/destroy/print); commit hooks (`mdp5_prepare_commit()`, `mdp5_wait_flush()`, `mdp5_complete_commit()`); `modeset_init()` builds encoders, planes, CRTCs; `mdp5_init()` constructs config/SMP/CTL/pipes/mixers/interfaces; `mdp5_dev_probe()` maps MMIO, clocks, IRQ, interconnect.
- Dependencies: DRM atomic/private object APIs, runtime PM, msm KMS/MMU/GPUVM helpers, mdp5 config/CTL/SMP/plane/crtc/encoder modules, DSI/HDMI subdrivers, interconnect and clock frameworks.
- Integration role: central assembly point between hardware description (`mdp5_cfg`), DRM objects, runtime power, IOMMU VM setup, and external display blocks.
- Risks: `mdp5_flush_commit()` is still `TODO`; enable/disable clock paths ignore individual `clk_prepare_enable()` failures; comments note undocumented “golden” register writes are omitted; several flows assume bootloader/hardware state is sane before Linux takes over.
- Study notes: interface-to-DSI mapping is derived from hardware config ordering, not a fixed numbering; modeset resource count is bounded by encoder count and mixer count; runtime suspend/resume just gates clocks via `mdp5_enable()`/`mdp5_disable()`.
