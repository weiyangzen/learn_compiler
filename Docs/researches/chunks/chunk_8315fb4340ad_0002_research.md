# Chunk Research: chunk_8315fb4340ad_0002

Source path: `sources/linux/drivers/gpu/drm/radeon/cik.c`
Line range: 9021-9807

## Scope

This chunk covers the tail of the CIK/DCE8 display watermark implementation, exported ASIC hooks for display bandwidth updates, GPU clock counter snapshots, UVD/VCE clock programming helpers, PCIe gen2/gen3 link-speed enablement, and CIK ASPM programming.

The range begins inside the comment for `dce8_dmif_request_bandwidth()` and ends at the closing brace of `cik_program_aspm()`. It depends on the preceding chunk for the `struct dce8_wm_params` definition and for the raw DRAM/data-return bandwidth helpers, and it depends on earlier/later file initialization paths for when these helpers are called.

## APIs And Entry Points

- `dce8_dmif_request_bandwidth(struct dce8_wm_params *wm)` is a static helper that estimates DMIF request bandwidth from display clock, 32 bytes per request unit, and a hard-coded 0.8 efficiency.
- `dce8_available_bandwidth(struct dce8_wm_params *wm)` returns the minimum of raw DRAM bandwidth, data-return bandwidth, and DMIF request bandwidth.
- `dce8_average_bandwidth(struct dce8_wm_params *wm)` computes average scanout bandwidth from source width, bytes per pixel, vertical scale ratio, and line time.
- `dce8_latency_watermark(struct dce8_wm_params *wm)` computes a latency watermark in ns, including memory-controller latency, chunk/cursor return time, display-controller latency, other active heads, line-buffer fill bandwidth, and vertical scaling/tap/interlace cases.
- `dce8_average_bandwidth_vs_dram_bandwidth_for_display()`, `dce8_average_bandwidth_vs_available_bandwidth()`, and `dce8_check_latency_hiding()` are boolean fit checks used by watermark programming.
- `dce8_program_watermarks(struct radeon_device *rdev, struct radeon_crtc *radeon_crtc, u32 lb_size, u32 num_heads)` calculates high-clock and low-clock watermarks for one CRTC and writes DPG latency watermark registers.
- `dce8_bandwidth_update(struct radeon_device *rdev)` is exported through the CIK display ASIC hook table. It counts enabled CRTCs, adjusts each line buffer, and programs watermarks for each CRTC.
- `cik_get_gpu_clock_counter(struct radeon_device *rdev)` is exported through the CIK ASIC hook table. It captures and returns the 64-bit RLC GPU clock counter under `gpu_clock_mutex`.
- `cik_set_uvd_clocks(struct radeon_device *rdev, u32 vclk, u32 dclk)` is exported through the UVD hook table and programs VCLK then DCLK via `cik_set_uvd_clock()`.
- `cik_set_vce_clocks(struct radeon_device *rdev, u32 evclk, u32 ecclk)` is exported through the VCE hook table and programs ECLK from the `ecclk` argument. The visible `evclk` parameter is not used in this implementation.
- `cik_pcie_gen3_enable(struct radeon_device *rdev)` is a static startup helper that enables PCIe gen2/gen3 link speeds when supported and allowed by module policy.
- `cik_program_aspm(struct radeon_device *rdev)` is a static startup helper that programs CIK PCIe ASPM/L0s/L1 and related SMC clock source settings.

## Control Flow

Display bandwidth update starts at `dce8_bandwidth_update()`. It returns immediately if KMS mode configuration is not initialized, updates display priority, counts enabled CRTCs, then iterates over all CRTCs. For each CRTC it obtains the mode, calls `dce8_line_buffer_adjust()`, and calls `dce8_program_watermarks()`.

`dce8_program_watermarks()` only performs detailed calculations when the CRTC is enabled, at least one head is active, and a mode pointer is present. It derives active and total line time from mode timing and pixel clock, clamps line time to 65535, then builds two `dce8_wm_params` structs: one for high clocks and one for low clocks. Under DPM it queries high/low mclk and sclk with `radeon_dpm_get_mclk()` and `radeon_dpm_get_sclk()`; otherwise it uses current clocks. Both paths populate display clock, source width, active/blank time, interlace flag, vertical scale ratio, scaler tap estimate, fixed 4-byte pixel size, line-buffer size, DRAM channel count, and active head count.

Each watermark path calls `dce8_latency_watermark()` and clamps the result to 65535. The fit-check helpers may emit a debug message saying priority should be forced high, but this chunk does not actually change priority in response. The function then selects watermark set A, writes `DPG_PIPE_LATENCY_CONTROL`, selects set B, writes it again, restores the original mask selection, and caches `line_time`, `wm_high`, and `wm_low` in `struct radeon_crtc` for later DPM use.

`dce8_latency_watermark()` computes available bandwidth first, then derives chunk return time, cursor return time, DC latency, aggregate other-head return time, and base latency. It chooses two or four max source lines per destination line based on vertical scaling, scaler taps, and interlace. It divides available bandwidth across heads, limits line-buffer fill bandwidth by DMIF and display-clock/pixel-size rates, converts the fill requirement to time, and adds any excess over active scanout time to the base latency.

Clock programming is synchronous and polling-based. `cik_set_uvd_clocks()` programs VCLK first and aborts on error before programming DCLK. `cik_set_uvd_clock()` asks AtomBIOS for dividers, updates the target SMC clock control register, then polls the supplied status register up to 100 times with 10 ms delays for `DCLK_STATUS`. `cik_set_vce_clocks()` similarly computes dividers, waits for `ECLK_STATUS`, writes `CG_ECLK_CNTL`, then waits for `ECLK_STATUS` again.

PCIe startup flow in this chunk is invoked from `cik_startup()` before memory-controller/GART/GPU initialization. `cik_pcie_gen3_enable()` exits for root-bus devices, disabled `radeon.pcie_gen2`, IGPs, non-PCIe devices, unknown/unsupported root-port speed, or non-PCIe endpoints. For gen3 it may retry equalization: it disables hardware autonomous width, renegotiates link width if current width is below detected width, loops up to ten times saving link-control state, quiescing the link, requesting redo equalization, sleeping 100 ms, restoring selected link-control bits, and clearing quiesce. It then forces software speed changes, writes the endpoint target link speed, initiates the speed change, and polls up to `rdev->usec_timeout` microseconds for completion.

`cik_program_aspm()` exits for disabled `radeon_aspm`, IGPs, or non-PCIe devices. It programs N_FTS override, forces recovery behavior, ignores EDB errors, sets L0s/L1 inactivity timers, optionally enables PLL power-off in L1, configures dynamic lane power state, checks root-port CLKPM support, and if present enables deeper PCIe/SMC clock powerdown sources. It finally enables PCIe memory light-sleep bits and may disable L0s inactivity if reverse transmit/receive bits and an all-ones N_FTS condition are observed.

## State And Data Effects

- Display register writes target `DPG_WATERMARK_MASK_CONTROL` and `DPG_PIPE_LATENCY_CONTROL` at each CRTC's `crtc_offset`.
- Per-CRTC cached state updated by this chunk includes `lb_vblank_lead_lines`, `line_time`, `wm_high`, and `wm_low`.
- Watermark calculations read mode timing fields, CRTC enabled state, `radeon_crtc->vsc`, `radeon_crtc->rmx_type`, DPM enablement, current/DPM sclk and mclk values, display priority, and DRAM channel count.
- `cik_get_gpu_clock_counter()` writes `RLC_CAPTURE_GPU_CLOCK_COUNT`, then reads `RLC_GPU_CLOCK_COUNT_LSB` and `RLC_GPU_CLOCK_COUNT_MSB`; serialization is via `rdev->gpu_clock_mutex`.
- UVD/VCE clock functions write SMC clock control registers including `CG_VCLK_CNTL`, `CG_DCLK_CNTL`, and `CG_ECLK_CNTL`; they poll SMC status registers and return `-ETIMEDOUT` if status never appears.
- PCIe speed programming reads and writes CIK PCIe port registers through `RREG32_PCIE_PORT()`/`WREG32_PCIE_PORT()` and endpoint/root PCIe capability registers through Linux PCIe helpers.
- ASPM programming mutates PCIe link control, PIF powerdown, lane power, PCIe memory light-sleep, and SMC clock source registers. These are hardware side effects with no rollback path in this chunk.

## Dependencies

- The watermark helpers depend on `struct dce8_wm_params`, `dce8_dram_bandwidth()`, `dce8_dram_bandwidth_for_display()`, `dce8_data_return_bandwidth()`, `dce8_line_buffer_adjust()`, and `cik_get_number_of_dram_channels()` from nearby earlier lines in `cik.c`.
- Fixed-point arithmetic depends on `fixed20_12` and helpers/macros such as `dfixed_const()`, `dfixed_div()`, `dfixed_mul()`, and `dfixed_trunc()`.
- Display state depends on DRM mode structures, Radeon mode structures, `DRM_MODE_FLAG_INTERLACE`, `RMX_OFF`, `DIV_ROUND_UP`, `min()`, and CRTC register field macros such as `LATENCY_WATERMARK_MASK()`, `LATENCY_LOW_WATERMARK()`, and `LATENCY_HIGH_WATERMARK()`.
- Power-management and clock paths depend on `rdev->pm`, `PM_METHOD_DPM`, `radeon_dpm_get_mclk()`, `radeon_dpm_get_sclk()`, `radeon_atom_get_clock_dividers()`, `struct atom_clock_dividers`, and SMC register access macros from `radeon.h`.
- Public hook wiring is outside this chunk: `radeon_asic.c` assigns `dce8_bandwidth_update`, `cik_get_gpu_clock_counter`, `cik_set_uvd_clocks`, and `cik_set_vce_clocks` into the CIK/Kaveri/Mullins ASIC tables; `radeon_asic.h` declares their prototypes.
- PCIe/ASPM code depends on Linux PCI core helpers (`pci_is_root_bus()`, `pci_is_pcie()`, `pcie_get_speed_cap()`, `pcie_capability_*()`), module parameters `radeon_pcie_gen2` and `radeon_aspm`, `rdev->pdev`, `rdev->flags`, `RADEON_IS_IGP`, `RADEON_IS_PCIE`, and `rdev->usec_timeout`.
- The static prototypes for `cik_pcie_gen3_enable()` and `cik_program_aspm()` are near the top of the file; their visible caller is `cik_startup()` in an earlier chunk.

## Risks And Invariants

- Several watermark divisions assume nonzero timing and bandwidth inputs. `dce8_latency_watermark()` divides by `available_bandwidth` and `wm->disp_clk` before checking `wm->num_heads == 0`; current callers avoid zero heads for the detailed path, but zero clocks or zero available bandwidth would still be unsafe.
- `dce8_average_bandwidth_vs_*()` divide by `wm->num_heads` with no internal guard. They are only safe under the caller's nonzero active-head condition.
- `dce8_check_latency_hiding()` divides `wm->lb_size` by `wm->src_width`; it relies on valid mode widths from KMS.
- Watermark pixel size is hard-coded to 4 bytes per pixel with an `XXX` comment. Formats with different bytes per pixel may get conservative or inaccurate watermarks.
- The "force priority to high" branches only log a debug message in this chunk. Any actual priority enforcement, if intended, must happen elsewhere.
- Watermark programming writes registers even for disabled CRTCs after the detailed calculation block, using zero/default `line_time` and watermark values. This appears intentional for clearing or programming inactive pipes but depends on hardware accepting those values.
- `cik_set_vce_clocks()` ignores `evclk`; callers expecting separate EVCLK/ECCLK programming cannot infer that from this function alone.
- Poll loops in UVD/VCE clock programming can block for about one second per status wait (`100 * 10 ms`). PCIe gen3 equalization can sleep for up to about one second before the final microsecond poll.
- `cik_pcie_gen3_enable()` reads `rdev->pdev->bus->self` into `root` before the root-bus early return. The value is not dereferenced before the return, but the assignment relies on normal PCI bus layout assumptions.
- PCIe link training and ASPM writes are platform-sensitive. Incorrect capability detection, firmware quirks, or register definitions can affect link stability, link width, power management, or resume behavior.
- ASPM local booleans are hard-coded false, so this chunk has no runtime quirk table to disable L0s, L1, PLL-off-in-L1, or CLKREQ programming for problematic systems.

## Unresolved Cross-Chunk References

- The exact definitions and legal ranges for `dce8_wm_params` inputs, fixed-point scaling, and preceding bandwidth helpers are outside this chunk, although the nearby earlier lines show their structure and formulas.
- The line-buffer allocation policy in `dce8_line_buffer_adjust()` is outside this chunk and determines `lb_size`, which heavily affects latency hiding and vblank lead lines.
- `cik_startup()` calls `cik_pcie_gen3_enable()` and `cik_program_aspm()`, but the surrounding initialization ordering, error handling, suspend/resume behavior, and teardown are outside this range.
- The DPM consumers of `radeon_crtc->wm_high`, `wm_low`, and `line_time` are outside this chunk; this report cannot verify how saved watermarks are later sent to the SMC.
- Register field macro definitions for DPG, RLC, SMC, and PCIe registers are in headers such as `cikd.h` and `radeon.h`, not in this chunk.
- Hardware reset values and board/ASIC-specific quirks for PCIe speed changes and ASPM are not visible here.
