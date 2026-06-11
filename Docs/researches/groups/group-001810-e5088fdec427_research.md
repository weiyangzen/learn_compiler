## `sources/bpf-next/drivers/gpu/drm/tegra/falcon.c`
- Purpose: generic Falcon microcontroller loader/boot helper for Tegra DRM engines. It reads firmware via Linux firmware API, endian-fixes it into a DMA-visible buffer, parses a simple NVIDIA firmware container, DMA-copies code/data into Falcon IMEM/DMEM, then starts the Falcon CPU.
- Important symbols: `falcon_wait_idle()`, `falcon_copy_chunk()`, `falcon_parse_firmware_image()`, `falcon_boot()`, `falcon_execute_method()`. Firmware parsing expects `struct falcon_fw_bin_header_v1` magic `0x10de` or `0x10fe`, `version == 1`, and fills `firmware.bin_data/code/data`.
- Dependencies/integration: uses MMIO offsets/macros from `falcon.h`, Linux `request_firmware()`, `release_firmware()`, DMA-facing `firmware.iova/virt`, and `readl_poll_timeout()` for scrub/DMA/idle waits. Callers must allocate/populate `falcon->firmware.virt` and `iova` before `falcon_load_firmware()`/`falcon_boot()`.
- Risks/study notes: `falcon_boot()` ignores return values from `falcon_copy_chunk()` inside the loops, so DMA queue-full failures would be dropped until final idle wait. Segment copies advance in fixed 256-byte steps with no visible remainder handling, implying firmware section sizing must match Falcon DMA granularity.

## `sources/bpf-next/drivers/gpu/drm/tegra/falcon.h`
- Purpose: Falcon register map, firmware container structs, and the public helper API used by Tegra engines with Falcon firmware.
- Important symbols: MMIO offsets like `FALCON_DMACTL`, `FALCON_DMATRFCMD`, `FALCON_CPUCTL`, interrupt masks/destinations, firmware structs `falcon_fw_bin_header_v1`, `falcon_fw_os_header_v1`, and runtime holders `falcon_firmware` / `falcon`.
- Dependencies/integration: depends on kernel `struct firmware`, DMA address types, device/MMIO ownership provided by engine drivers such as NVDEC/NVJPG.
- Risks/study notes: `struct falcon_fw_os_app_v1` exists but is unused here; container layout support is explicitly version-1 only. `falcon_firmware_section.offset` is `unsigned long`, while DMA/I/O fields are `dma_addr_t`, so code reading should keep address-space distinctions straight.

## `sources/bpf-next/drivers/gpu/drm/tegra/fb.c`
- Purpose: Tegra DRM framebuffer helpers: map GEM planes to Tegra BOs, decode NVIDIA modifiers into Tegra tiling metadata, allocate/init `drm_framebuffer`, and validate user-created framebuffers.
- Important symbols: `tegra_fb_get_plane()`, `tegra_fb_is_bottom_up()`, `tegra_fb_get_tiling()`, `tegra_fb_alloc()`, `tegra_fb_create()`.
- Dependencies/integration: uses DRM GEM framebuffer helpers, Tegra BO types/flags from `gem.h`, and NVIDIA DRM format modifiers. `tegra_fb_get_tiling()` feeds later plane programming in display code.
- Risks/study notes: `tegra_fb_create()` validates plane size from pitch/height/offset math but does not visibly guard integer overflow in the intermediate `size` calculation. Modifier support is strict; unknown modifiers are rejected with `-EINVAL`.

## `sources/bpf-next/drivers/gpu/drm/tegra/fbdev.c`
- Purpose: fbdev emulation glue on top of Tegra DRM, including mmap support and fbdev framebuffer allocation.
- Important symbols: `tegra_fb_mmap()`, `tegra_fbdev_fb_destroy()`, `tegra_fbdev_driver_fbdev_probe()`, `tegra_fb_ops`.
- Dependencies/integration: uses `drm_fb_helper`, Tegra GEM mmap path (`__tegra_gem_mmap()`), `tegra_bo_create()`, `tegra_fb_alloc()`, and legacy fbdev `fb_info` fields such as `screen_buffer` and `fix.smem_start`.
- Risks/study notes: probe does a special `vmap()` only when `bo->pages` exists, matching IOMMU-backed BOs; cleanup must mirror that mapping. The destroy path assumes plane 0 backing storage semantics from Tegra BOs.

## `sources/bpf-next/drivers/gpu/drm/tegra/firewall.c`
- Purpose: validates host1x command streams before submission, primarily by ensuring address-register writes point only into mapped submit buffers and that class/opcode usage is allowed.
- Important symbols: `tegra_drm_fw_validate()`, helpers `fw_check_addr_valid()`, `fw_check_reg()`, `fw_check_regs_seq()`, `fw_check_class()`, and the local HOST1X opcode enum.
- Dependencies/integration: depends on submit-time state (`tegra_drm_submit_data`, used mappings), and per-client policy hooks `is_addr_reg` / `is_valid_class`. This is a security boundary for user-submitted pushbuffers.
- Risks/study notes: unsupported opcodes immediately fail. `SETPYLD` gates `_W` opcodes, so malformed streams without payload are rejected early. Validation only sees registers/classes known by client ops; gaps there weaken protection.

## `sources/bpf-next/drivers/gpu/drm/tegra/gem.c`
- Purpose: core Tegra GEM/BO implementation, covering allocation, IOMMU mapping, DMA-BUF import/export, host1x pin/unpin/mmap operations, mmap fault handling, and dumb-buffer support.
- Important symbols: `tegra_bo_create*()`, `tegra_bo_iommu_map()/unmap()`, `tegra_bo_pin()/unpin()`, `__tegra_gem_mmap()`, PRIME ops (`tegra_gem_prime_*`), `tegra_bo_free_object()`.
- Dependencies/integration: spans DRM GEM, host1x BO API, DMA API, IOMMU API, DRM MM allocator, SG tables, and DMA-BUF. Display and engines consume `host1x_bo`/GEM objects through this layer.
- Risks/study notes: lifetime and mapping mode split is central: DMA API path uses contiguous `dma_alloc_wc()`, IOMMU path uses page arrays + SG + internally managed IOVA. Imported dma-bufs under IOMMU are attached/map-attached on import, then also attach/map on per-device pin for non-DRM devices; study call chains carefully to avoid mixing the two mapping models.
- Study focus: error unwinds are dense; imported-buffer cleanup in `tegra_bo_import()`/`tegra_bo_free_object()` and page-backed mmap behavior (`VM_MIXEDMAP` vs `dma_mmap_wc`) are the high-value paths.

## `sources/bpf-next/drivers/gpu/drm/tegra/gem.h`
- Purpose: public Tegra GEM/BO type definitions and API declarations.
- Important symbols: `struct tegra_bo`, tiling enums `TEGRA_BO_TILING_MODE_*`, sector-layout enums, `TEGRA_BO_BOTTOM_UP`, conversion helpers `to_tegra_bo()` / `host1x_to_tegra_bo()`.
- Dependencies/integration: documents the four storage/mapping modes in a useful table: allocated/imported crossed with DMA API/IOMMU API. Other subsystems rely on `iova`, `pages`, `sgt`, `dma_buf`, and tiling fields.
- Risks/study notes: `tegra_bo.size` is explicitly the IOMMU-mapped size, not always equal to `gem.size`; callers need to distinguish those. The header makes the BO dual-role explicit: DRM GEM object plus host1x BO.

## `sources/bpf-next/drivers/gpu/drm/tegra/gr2d.c`
- Purpose: host1x/DRM client driver for the 2D engine, including channel/syncpoint setup, runtime PM/reset/clock handling, and firewall address-register metadata.
- Important symbols: `gr2d_init()/exit()`, `gr2d_open_channel()`, `gr2d_is_addr_reg()`, `gr2d_is_valid_class()`, runtime PM callbacks, `gr2d_addr_regs[]`, SoC match/config tables.
- Dependencies/integration: registers as a `tegra_drm_client`, submits through `tegra_drm_submit`, uses host1x channel and syncpoint infrastructure, optional IOMMU attach, and reset/clock APIs.
- Risks/study notes: address validation bitmap is the engine-specific input to `firewall.c`; missing registers there would permit invalid commands or reject valid ones. Runtime suspend intentionally avoids asserting the main GR2D reset to prevent host1x command processor hangs; that comment is important hardware context.

## `sources/bpf-next/drivers/gpu/drm/tegra/gr2d.h`
- Purpose: register indices for GR2D address-bearing registers and total register-space bound used by the firewall bitmap.
- Important symbols: `GR2D_*_BASE_ADDR` constants and `GR2D_NUM_REGS`.
- Dependencies/integration: consumed by `gr2d.c` to populate `addr_regs` and validate offsets by class.
- Risks/study notes: small header, but correctness is security-relevant because `gr2d_is_addr_reg()` trusts these offsets.

## `sources/bpf-next/drivers/gpu/drm/tegra/gr3d.c`
- Purpose: host1x/DRM client driver for the 3D engine, similar to GR2D but with more elaborate clock/reset/power-domain handling and a much larger address-register bitmap.
- Important symbols: `gr3d_init()/exit()`, `gr3d_is_addr_reg()`, `gr3d_power_up_legacy_domain()`, `gr3d_init_power()`, runtime PM callbacks, `gr3d_addr_regs[]`, SoC descriptors with `num_clocks/num_resets`.
- Dependencies/integration: integrates host1x, DRM submit path, reset bulk APIs, clock bulk APIs, OPP, PM domains / legacy powergates, and firewall validation.
- Risks/study notes: power sequencing supports both modern GENPD DTs and older manual powergating paths; that split is a likely maintenance hotspot. Unlike GR2D, there is no `is_valid_class` hook, so firewall class validity falls back to exact base class matching.

## `sources/bpf-next/drivers/gpu/drm/tegra/gr3d.h`
- Purpose: GR3D register-offset macros for address-bearing resources and the register-space bound.
- Important symbols: macros like `GR3D_IDX_ATTRIBUTE(x)`, `GR3D_TEX_TEX_ADDR(x)`, `GR3D_GLOBAL_SURFADDR(x)`, `GR3D_NUM_REGS`.
- Dependencies/integration: used to build the `addr_regs` bitmap in `gr3d.c`.
- Risks/study notes: these macros encode sparse high offsets up to `0xe88`; the large bitmap size in `gr3d.c` is directly driven by this header.

## `sources/bpf-next/drivers/gpu/drm/tegra/hda.c`
- Purpose: decodes HDA audio format bitfields into a simpler `tegra_hda_format`.
- Important symbols: `tegra_hda_parse_format()`.
- Dependencies/integration: relies on ALSA HDA verb/format macros from `<sound/hda_verbs.h>` and is used by HDMI HDA interrupt handling.
- Risks/study notes: sample-rate scaling uses integer arithmetic `*= (mul + 1) / (div + 1)`, so order/rounding are fixed by integer truncation. Invalid bit-depth encodings warn and fall back to 8-bit.

## `sources/bpf-next/drivers/gpu/drm/tegra/hda.h`
- Purpose: lightweight shared format struct and parser declaration for HDA-derived HDMI audio configuration.
- Important symbols: `struct tegra_hda_format`, `tegra_hda_parse_format()`.
- Dependencies/integration: included by HDMI code to store current audio state.
- Risks/study notes: fields are purely decoded state; no transport/config logic lives here.

## `sources/bpf-next/drivers/gpu/drm/tegra/hdmi.c`
- Purpose: full Tegra HDMI output driver: connector/encoder setup, TMDS PHY programming, HDMI infoframes, audio configuration for SPDIF/HDA, debugfs register dump, hotplug/audio IRQ handling, runtime PM, and SoC-specific signal tuning.
- Important symbols: large `tegra_hdmi` state struct; audio helpers `tegra_hdmi_get_audio_config()`, `tegra_hdmi_setup_audio()`, `tegra_hdmi_reconfigure_audio()`; infoframe helpers; encoder hooks `tegra_hdmi_encoder_enable()/disable()/atomic_check()`; probe/init/runtime PM; IRQ handler `tegra_hdmi_irq()`.
- Dependencies/integration: ties together host1x client lifecycle, `tegra_output`, display controller programming (`tegra_dc_*`), regulators, clocks/resets, OPP, HDMI codec platform device for non-HDA SoCs, HDA parser, EDID/ELD, DRM connector/bridge paths, and many register definitions from `hdmi.h`.
- Risks/study notes: audio and display paths are serialized with `audio_lock` plus IRQ masking, which is crucial because the IRQ can reprogram audio live. The fixed-point search in `tegra_hdmi_get_audio_config()` is sensitive logic worth studying. There are multiple SoC register-layout branches (`has_hda`, `has_hbr`, `has_sor_io_peak_current`), so any change must preserve per-generation behavior.
- Study focus: enable sequence programs DC timing, SOR PLL/power, TMDS drive tables, infoframes, and audio in a tightly ordered path; that order is part of the hardware contract.

## `sources/bpf-next/drivers/gpu/drm/tegra/hdmi.h`
- Purpose: exhaustive HDMI/SOR/audio register definitions and bitfield macros used by `hdmi.c`.
- Important symbols: SOR state/power/PLL macros, infoframe control fields, audio ACR/N/FS fields, interrupt bits, drive/peak current enumerations, HDA scratch/ELD registers.
- Dependencies/integration: this is the ABI layer between `hdmi.c` and hardware MMIO; TMDS tuning tables in `hdmi.c` are built from these macros.
- Risks/study notes: many values are SoC-generation-specific despite sharing names; `hdmi.c` handles that by selecting different tables/configs. Because offsets are word-indexed in `hdmi.c` (`offset << 2`), these constants are register indices, not byte offsets.

## `sources/bpf-next/drivers/gpu/drm/tegra/hub.c`
- Purpose: Tegra display hub and shared-plane support for newer SoCs, including windowgroup ownership/reset management, shared-plane atomic programming, hub-wide atomic private state, and hub clock-parent selection.
- Important symbols: windowgroup enable/disable helpers, `tegra_shared_plane_atomic_check()/update()/disable()`, scaler coefficient loader, `tegra_shared_plane_create()`, hub private state helpers, `tegra_display_hub_atomic_check()/commit()`, runtime PM/probe/remove.
- Dependencies/integration: depends heavily on `dc.h`/`plane.h`, host1x runtime, reset/clock management, DRM atomic private objects, and Tegra-specific windowgroup registers. Shared planes are exposed as DRM universal planes.
- Risks/study notes: ownership transfer across heads is stateful and can warn if hardware owner and software attachment diverge. Atomic update contains substantial format/tiling/scaling programming and 64-bit address handling for Tegra194 GPU-sector-layout swizzle via bit 39. There is a visible likely coordinate quirk: `DC_WINBUF_CROPPED_POINT` packs `OFFSET_X(src_y)` and `OFFSET_Y(src_x)`, worth cross-checking against hardware docs.
- Study focus: windowgroup/usecount logic and hub clock-parent selection are the architectural parts; scaler coefficient programming and plane update path are the hardware-heavy parts.

## `sources/bpf-next/drivers/gpu/drm/tegra/hub.h`
- Purpose: shared data structures and APIs for display hub/windowgroup/shared-plane support.
- Important symbols: `struct tegra_windowgroup`, `struct tegra_shared_plane`, `struct tegra_display_hub_soc`, `struct tegra_display_hub`, `struct tegra_display_hub_state`, and exported prepare/cleanup/atomic helpers.
- Dependencies/integration: referenced by display hub and plane creation/commit code; also exposes a couple of hub register definitions.
- Risks/study notes: `parent` in `tegra_windowgroup` can be NULL for orphaned groups, and callers explicitly handle that. Hub state stores chosen `dc`, `clk`, and target `rate` for commit-time clock routing.

## `sources/bpf-next/drivers/gpu/drm/tegra/mipi-phy.c`
- Purpose: generic MIPI D-PHY timing helper: produce default timings from lane period and validate timing sets against spec-derived limits.
- Important symbols: `mipi_dphy_timing_get_default()` and `mipi_dphy_timing_validate()`.
- Dependencies/integration: standalone math helper used by display/DSI-style code; depends only on simple kernel helpers/macros.
- Risks/study notes: defaults deliberately encode one interpretation choice for `T_HS-TRAIL`, assuming reverse-direction HS support (`n = 4`). Validation is strict and spec-shaped; callers must supply timings in nanoseconds, matching the header contract.

## `sources/bpf-next/drivers/gpu/drm/tegra/mipi-phy.h`
- Purpose: D-PHY timing struct and helper declarations.
- Important symbols: `struct mipi_dphy_timing` with all global timing parameters, plus the two helper prototypes.
- Dependencies/integration: shared contract for any caller generating or validating D-PHY timings.
- Risks/study notes: comments say all values are nanoseconds; callers must convert from UI/bitrate correctly before using the helpers.

## `sources/bpf-next/drivers/gpu/drm/tegra/nvdec.c`
- Purpose: NVDEC engine driver with two boot paths: Falcon firmware boot for Tegra210/186/194 and RISC-V bootrom flow for Tegra234. Also handles host1x/DRM client registration, clocks, reset, runtime PM, and firmware DMA buffer allocation.
- Important symbols: `nvdec_boot_falcon()`, `nvdec_boot_riscv()`, `nvdec_wait_debuginfo()`, `nvdec_load_falcon_firmware()`, runtime PM callbacks, `nvdec_config`, probe/remove paths.
- Dependencies/integration: uses `falcon.*` helpers, `riscv.*` helpers, host1x channel/syncpoint, stream-ID programming via `vic.h` register macros, Tegra memory-controller carveout API for RISC-V images, and shared-domain allocation via `tegra_drm_alloc/free()`.
- Risks/study notes: runtime resume is effectively the boot sequence. Shared-domain firmware allocation requires an extra `dma_map_single()` solely to obtain a physical address for cache maintenance. Probe always calls `falcon_exit()` on remove even for RISC-V configs; that is harmless only because `falcon_init()` is skipped and `falcon_exit()` just conditionally releases firmware.
- Study focus: distinguish the two firmware models clearly: Falcon parses container images itself, while RISC-V relies on DT-provided descriptor offsets and bootrom DMA registers.

## `sources/bpf-next/drivers/gpu/drm/tegra/nvjpg.c`
- Purpose: simpler Falcon-backed NVJPG engine driver with runtime-PM boot and DRM client registration.
- Important symbols: `nvjpg_load_falcon_firmware()`, runtime PM callbacks, `nvjpg_init()/exit()`, `nvjpg_can_use_memory_ctx()`, probe/remove.
- Dependencies/integration: uses the same Falcon firmware loading pattern as NVDEC, but no host1x channel/syncpoint is allocated and client ops are minimal.
- Risks/study notes: `can_use_memory_ctx` always reports false, unlike NVDEC. Runtime suspend only disables the clock; there is no explicit channel stop or reset path visible here, reflecting the simpler integration.

## `sources/bpf-next/drivers/gpu/drm/tegra/output.c`
- Purpose: common output helper layer for Tegra connectors/bridges/panels: mode enumeration, HPD detection/IRQ handling, EDID/CEC hookup, DT parsing, and output lifecycle.
- Important symbols: `tegra_output_connector_get_modes()`, `tegra_output_connector_detect()`, `tegra_output_probe()/remove()`, `tegra_output_init()/exit()`, `tegra_output_find_possible_crtcs()`, suspend/resume helpers.
- Dependencies/integration: integrates DRM panel/bridge/EDID helpers, I2C DDC, GPIO HPD, DT properties (`nvidia,panel`, `nvidia,ddc-i2c-bus`, `nvidia,edid`, `nvidia,hpd`), and CEC notifier support.
- Risks/study notes: panel-provided modes take precedence over EDID. HPD IRQ is intentionally disabled until connector init to avoid races. `tegra_output_find_possible_crtcs()` falls back to `0x3` if DT linkage is missing, which is pragmatic but broad.

## `sources/bpf-next/drivers/gpu/drm/tegra/plane.c`
- Purpose: common Tegra plane infrastructure: DRM plane funcs/state management, framebuffer pin/unpin, format translation, memory-bandwidth estimation, legacy transparency setup, and interconnect-path acquisition.
- Important symbols: `tegra_plane_prepare_fb()/cleanup_fb()`, `tegra_plane_state_add()`, `tegra_plane_format()`, `tegra_plane_format_is_yuv()`, `tegra_plane_setup_legacy_state()`, `tegra_plane_interconnect_init()`, `tegra_plane_funcs`.
- Dependencies/integration: bridges DRM atomic helpers, Tegra BO pinning through host1x, display-controller SoC capabilities, ICC/interconnect APIs, and legacy DC window format encodings.
- Risks/study notes: display pinning requires contiguous memory when there is no shared IOMMU group; multi-chunk mappings are rejected for display scanout. Bandwidth math is approximate and converted to ICC units; tiled-memory x2 penalty for some SoCs is encoded here. Format conversion is a critical compatibility table and includes byte-swap handling for packed YUV variants.
- Study focus: legacy opacity/transparency logic only applies to old hardware semantics and pulls sibling planes into atomic state when z-order/transparency changes.

## `sources/bpf-next/drivers/gpu/drm/tegra/plane.h`
- Purpose: plane object/state definitions and shared APIs.
- Important symbols: `struct tegra_plane`, `struct tegra_cursor`, `struct tegra_plane_state`, blending state struct, conversion helpers, and declarations for prepare/cleanup/state-add/format helpers.
- Dependencies/integration: plane state stores pinned mappings and resolved IOVAs for up to 3 planes, plus decoded tiling/format/bandwidth fields consumed by display update paths.
- Risks/study notes: `total_peak_memory_bandwidth` exists in state but is not populated in visible code, suggesting aggregation happens elsewhere or is pending.

## `sources/bpf-next/drivers/gpu/drm/tegra/rgb.c`
- Purpose: RGB/LVTTL output driver for DC-attached panels/bridges, with direct DC register tables for enable/disable and clock-parent handling.
- Important symbols: `rgb_enable[]` / `rgb_disable[]` register tables, `tegra_rgb_encoder_enable()/disable()/atomic_check()`, `tegra_dc_rgb_probe()/remove()/init()/exit()`.
- Dependencies/integration: uses `tegra_output`, display-controller register writes, panel-to-bridge wrapping, and clock topology involving `pll_d_out0`, optional `pll_d2_out0`, parent clock, and DC clock.
- Risks/study notes: atomic clock check has an important policy split: if parent PLL rate changes are allowed, DC runs at 2x pixel clock for finer pulse positioning; otherwise it uses divider-only matching. RGB outputs are restricted to their parent DC, unlike more flexible outputs.

## `sources/bpf-next/drivers/gpu/drm/tegra/riscv.c`
- Purpose: helper for Tegra engines booted through an embedded RISC-V bootrom, including DT descriptor reads and bootrom DMA register programming.
- Important symbols: `tegra_drm_riscv_read_descriptors()`, `tegra_drm_riscv_boot_bootrom()`, local MMIO offsets like `RISCV_BCR_DMAADDR_*`, `RISCV_BR_RETCODE`.
- Dependencies/integration: uses OF properties for bootloader/OS manifest/code/data offsets and polls a bootrom return-code register for success.
- Risks/study notes: descriptor reader only fills manifest/code/data offsets even though the descriptor struct also has size fields; size is unused in visible code. Boot addresses are written shifted right by 8, matching hardware address granularity.

## `sources/bpf-next/drivers/gpu/drm/tegra/riscv.h`
- Purpose: shared RISC-V boot descriptor/state structs and helper declarations.
- Important symbols: `struct tegra_drm_riscv_descriptor`, `struct tegra_drm_riscv`, and the two helper prototypes.
- Dependencies/integration: used by NVDEC’s Tegra234 path.
- Risks/study notes: struct includes `code_size`/`data_size`, but visible code never populates or consumes them; current contract is effectively offset-only.
