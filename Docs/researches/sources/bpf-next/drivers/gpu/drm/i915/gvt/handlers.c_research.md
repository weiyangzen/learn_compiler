# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/handlers.c

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/handlers.c`
Purpose: central MMIO emulation/registration table for GVT-g. It maps tracked guest register offsets to per-register read/write handlers, initializes device-specific handler sets for BDW/SKL/BXT families, and provides generic tracked-MMIO read/write dispatch plus restore paths after resume.

Important symbols/configuration: `intel_gvt_get_device_type()`, `setup_mmio_info()`, `intel_vgpu_mmio_reg_rw()`, `intel_gvt_setup_mmio_info()`, `intel_gvt_restore_fence()`, `intel_gvt_restore_mmio()`. The `MMIO_*` macros build handler tables with flags like `F_RO`, `F_MODE_MASK`, `F_GMADR`, `F_PM_SAVE`, `F_CMD_ACCESS`. Device masks `D_BDW`, `D_SKL`, `D_BXT`, etc. drive per-platform registration. `find_mmio_block()`/PVINFO block handling splits large MMIO ranges from individually tracked registers.

Dependencies/integration: depends heavily on i915 register definitions, engine topology, display register macros, GVT IRQ helpers (`intel_vgpu_reg_*_handler`), scheduler submission state, fence writeback, virtual display/DP AUX/I2C helpers, and guest pvinfo/page-table notification flows. `kvmgt.c` initialization calls `intel_gvt_setup_mmio_info()`, while `mmio.c` uses `intel_vgpu_mmio_reg_rw()` for live emulation.

Risks: very stateful and hardware-generation-specific. Many handlers synthesize status bits rather than reflecting hardware; drift from real i915 register semantics is a compatibility risk. Failsafe mode is triggered by unsupported guest behavior, so incorrect detection could degrade the VM. The huge manually enumerated MMIO list is error-prone for omissions/duplicates; `handle_mmio()` explicitly fails on duplicate registration.

Study notes: key conceptual split is between tracked virtual registers (`vgpu_vreg`) and occasional real hardware reads/writes (`mmio_read_from_hw`, fence restore, PM restore). Most interesting special cases are DP AUX/DPCD emulation, display flip/vblank event generation, execlist enable detection, forcewake emulation, PVINFO guest-host notifications, and platform-specific PLL/powerwell state synthesis.
