# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_kms.c

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_kms.c`
- Purpose: main DPU KMS driver implementation for probe/init, DRM object creation, runtime PM, display enumeration, debugfs, snapshots, MMU/VM setup, and commit/vblank orchestration.
- Important symbols: `dpu_kms_hw_init()` is the central bring-up path that reads the catalog from DT match data, maps MMU/UBWC/VBIF resources, initializes RM/top/VBIF/IRQ/perf, creates DRM objects, and seeds VBIF memtypes; `_dpu_kms_setup_displays()` builds DSI/DP/HDMI/WB encoders/connectors; `kms_funcs` wires the driver into MSM KMS callbacks.
- Debug/ops: debugfs includes hardware log mask, danger/safe status, VBIF/IRQ hooks, and per-SSPP register dumps; snapshot support walks catalog blocks and captures their MMIO windows.
- Dependencies: large integration hub pulling in DRM core, MSM KMS infrastructure, UBWC, RM, encoder/crtc/plane/writeback code, hardware block init functions, and DT match tables for many Qualcomm SoCs.
- Integration role: owns the lifetime of `struct dpu_kms`, global atomic state, runtime PM clock handling, and the bridge from platform device to DRM modeset objects.
- Risks/study notes: behavior is heavily version- and catalog-dependent; writeback initialization hardcodes `WB_2` as the only exposed DPU WB instance; DP PHY programming for SC8180X is hardcoded in software rather than data-driven; several debugfs reads temporarily resume runtime PM, so power-state assumptions matter.
