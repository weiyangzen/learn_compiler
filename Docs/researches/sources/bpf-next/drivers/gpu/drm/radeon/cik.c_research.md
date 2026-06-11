# Research: sources/bpf-next/drivers/gpu/drm/radeon/cik.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/radeon/cik.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/radeon/cik.c/chunk-84582b7e6b41-00001-of-00002_research.md` |
| 2 | 262144-285820 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/radeon/cik.c/chunk-84582b7e6b41-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-84582b7e6b41-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/radeon/cik.c`

**Purpose:** Partial implementation of Radeon CIK/Sea Islands GPU support: firmware discovery/loading, golden register programming, memory controller/GART setup, command processor rings, compute queues, RLC clock/power gating, interrupt handling, reset paths, UVD/VCE bring-up, and beginning of DCE8 display watermark helpers.

**Important symbols/configuration:**
- Firmware declarations cover Bonaire, Hawaii, Kaveri, Kabini, Mullins in both legacy uppercase and newer lowercase firmware formats.
- `cik_init_microcode()` selects required firmware by `rdev->family`, validates new-format firmware with `radeon_ucode_validate()`, rejects mixed old/new firmware, and handles dGPU-only MC/SMC firmware.
- Large golden-register tables configure chip-specific defaults: `bonaire_*`, `spectre_*`, `kalindi_*`, `hawaii_*`, `godavari_golden_registers`.
- Register access helpers include DIDT/PCIE indirect register locks, doorbell read/write, SRBM instance selection, SE/SH broadcast selection, and temperature reads.
- CP/ring functions include `cik_ring_test()`, `cik_ring_ib_execute()`, `cik_cp_gfx_resume()`, `cik_cp_compute_resume()`, fence emitters, semaphores, and CP DMA copy.
- VM/GART path: `cik_vm_init()`, `cik_pcie_gart_enable()`, `cik_vm_flush()`, `cik_vm_decode_fault()`.
- Reset path: `cik_gpu_check_soft_reset()`, `cik_gpu_soft_reset()`, `cik_gpu_pci_config_reset()`, `cik_asic_reset()`.
- Interrupt path: `cik_irq_init()`, `cik_irq_set()`, `cik_irq_ack()`, `cik_irq_process()`.
- Display helpers visible at end: `dce8_program_fmt()`, `dce8_line_buffer_adjust()`, DRAM/display bandwidth helpers; chunk cuts off during `dce8_dmif_requ...`.

**Dependencies:** Heavy integration with Radeon DRM core types and helpers from included headers: `radeon_device`, rings, fences, BO/GART/VM managers, ATOM BIOS, UVD/VCE, audio, power management, SDMA, RLC, fixed-point math, PCI, Linux firmware API, DRM vblank handling, and many CIK register macros from `cikd.h`/related headers.

**Integration role:** This file is a central ASIC backend for CIK-family devices. `cik_init()` performs BIOS/ATOM setup, scratch/surface/clock/fence/memory initialization, firmware loading, PM setup, ring allocation, doorbell allocation, UVD/VCE init, GART init, and `cik_startup()`. `cik_startup()` then programs MC/GART/GPU state, allocates RLC/WB/MEC buffers, starts fence drivers and media engines, initializes IRQs/rings, resumes CP/SDMA/UVD/VCE, and initializes IB/VM/audio. `cik_suspend()`, `cik_resume()`, and `cik_fini()` provide lifecycle symmetry.

**Risks / sharp edges:**
- Firmware handling is brittle by design: exact legacy sizes are enforced, new firmware must be all-new, and missing MC firmware on dGPU is fatal after startup failure handling.
- Many register tables are raw magic constants; mistakes are hard to review and hardware-specific.
- Several comments mark unresolved areas: VCE allowed-info TODO, SDMA RLC TODO, “XXX” around tiling, clear-state raster config for APUs, MC settings, endian handling for compute write pointers, and compute interrupt/reset behavior.
- Timeout loops use `rdev->usec_timeout`; failed waits often continue after logging or rely on later tests/resets.
- Interrupt routing has duplicated switch logic and some apparent suspicious cases: pipe `3` maps to `cp_m1p2`/`cp_m2p2` rather than pipe3 variables in visible code.
- Hardware state mutation requires strict ordering: CG/PG disable before reset, RLC safe/halt sequences before clock-gating changes, MC stop/resume around memory-controller programming.
- Chunk is partial, so later display watermark implementation and any subsequent functions are unavailable.

**Study notes:**
- Read lifecycle first: `cik_init()` → `cik_startup()` → `cik_cp_resume()`/`cik_sdma_resume()`/IRQ/media setup, then compare `cik_suspend()`/`cik_fini()`.
- Firmware format split is central: old blobs are big-endian raw arrays, new blobs have headers and little-endian ucode arrays.
- Rings are split into gfx, two compute queues, two SDMA queues, UVD, and VCE; fences are the common completion mechanism across them.
- VMID 0 is kernel/system physical addressing; VMIDs 1-15 are userspace VM contexts restored/programmed by GART/VM code.
- RLC manages more than interrupts here: it is also tied to clear state, save/restore tables, clock gating, power gating, CU masks, and safe-mode transitions.

### Chunk 2: `chunk-84582b7e6b41-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/radeon/cik.c`

Partial chunk covering CIK/Radeon display watermark, media-clock, GPU clock-counter, PCIe speed, and ASPM programming helpers.

**Purpose:**  
Implements low-level Southern Islands/CIK-era Radeon hardware programming paths. This chunk is mostly about display bandwidth/watermark calculation for DCE8, UVD/VCE clock setup, GPU clock counter reads, PCIe Gen2/Gen3 link-speed enablement, and PCIe ASPM tuning.

**Important symbols/configuration:**

- `dce8_dmif_request_bandwidth()`, `dce8_available_bandwidth()`, `dce8_average_bandwidth()` compute display bandwidth values using `fixed20_12` arithmetic and helper functions like `dfixed_const`, `dfixed_div`, `dfixed_mul`, `dfixed_trunc`.
- `dce8_latency_watermark()` computes latency watermark in ns from memory/display bandwidth, display clock, scaling state, active/blank timing, line buffer fill time, and number of active heads.
- `dce8_average_bandwidth_vs_dram_bandwidth_for_display()`, `dce8_average_bandwidth_vs_available_bandwidth()`, `dce8_check_latency_hiding()` are validation predicates used before/while programming watermarks.
- `dce8_program_watermarks()` builds high-clock and low-clock `struct dce8_wm_params`, computes latency watermarks A/B, programs `DPG_WATERMARK_MASK_CONTROL` and `DPG_PIPE_LATENCY_CONTROL`, and stores values back into `radeon_crtc`.
- `dce8_bandwidth_update()` counts enabled CRTCs, adjusts line buffers with `dce8_line_buffer_adjust()`, then programs watermarks for each CRTC.
- `cik_get_gpu_clock_counter()` captures and returns the 64-bit GPU clock counter using `RLC_CAPTURE_GPU_CLOCK_COUNT`, protected by `rdev->gpu_clock_mutex`.
- `cik_set_uvd_clock()`, `cik_set_uvd_clocks()` program UVD `vclk`/`dclk` dividers through SMC registers and poll status bits.
- `cik_set_vce_clocks()` programs the VCE/eclk divider, though the visible code uses `ecclk` and does not visibly use `evclk`.
- `cik_pcie_gen3_enable()` negotiates PCIe Gen3/Gen2 speed depending on root-port capability, module/global option `radeon_pcie_gen2`, device flags, and current link state.
- `cik_program_aspm()` programs PCIe ASPM-related register fields, L0s/L1 inactivity, PLL power-down behavior, clock request support, and link-memory light-sleep bits.

**Dependencies and integration role:**

- Heavily depends on Radeon register access macros: `RREG32`, `WREG32`, `RREG32_SMC`, `WREG32_SMC`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`.
- Uses DRM mode structures and CRTC state: `struct drm_display_mode`, `struct radeon_crtc`, `mode->crtc_hdisplay`, `mode->crtc_htotal`, `mode->clock`, `DRM_MODE_FLAG_INTERLACE`.
- Uses power-management state from `rdev->pm`, including DPM paths via `radeon_dpm_get_mclk()` and `radeon_dpm_get_sclk()`.
- Depends on PCIe core helpers: `pci_is_root_bus`, `pci_is_pcie`, `pcie_get_speed_cap`, `pcie_capability_read_word`, `pcie_capability_clear_and_set_word`, etc.
- The display watermark path integrates with mode setting and DPM: programmed values are also saved in `radeon_crtc->line_time`, `wm_high`, and `wm_low`.

**Risks and edge cases:**

- Several calculations divide by values from hardware/display state: `available_bandwidth`, `wm->disp_clk`, `wm->num_heads`, `wm->src_width`, and derived `lb_fill_bw`. Some callers guard `num_heads`, but not every divisor is locally protected.
- Watermark logic hardcodes `bytes_per_pixel = 4` with an explicit `XXX`, so non-32bpp framebuffer modes may be approximated incorrectly.
- `dce8_latency_watermark()` has multiple unit conversions and integer truncations; rounding behavior can materially affect underflow margin.
- PCIe speed changes and equalization retry directly manipulate link-control registers and include polling/timeouts; failures may silently leave hardware at existing speed except where timeout is returned in clock helpers.
- `cik_set_vce_clocks()` accepts both `evclk` and `ecclk`, but this visible chunk only uses `ecclk`.
- `cik_program_aspm()` has local booleans initialized to false and no visible policy override in this chunk, so all supported ASPM subpaths are effectively enabled unless earlier device checks return.

**Study notes:**

- Read the watermark helpers as a pipeline: compute available bandwidth, compute average demand, compute latency watermark, validate latency hiding, then program A/B watermarks for high/low clocks.
- `wm_high` and `wm_low` differ mainly by selected memory/system clocks; display mode geometry is copied into both.
- Register programming is offset per CRTC using `radeon_crtc->crtc_offset`.
- The PCIe functions are hardware bring-up/tuning code: they are less algorithmic and more about carefully sequencing register writes, capability checks, waits, and status polling.
- This chunk is ABI/binary-tooling relevant because it encodes exact register fields, bit masks, timing constants, and hardware-visible programming sequences.
