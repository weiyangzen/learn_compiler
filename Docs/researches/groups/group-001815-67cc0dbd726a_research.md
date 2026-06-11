## `sources/bpf-next/drivers/gpu/drm/tiny/arcpgu.c`
- Purpose: DRM tiny driver for Synopsys ARC PGU display hardware using `drm_simple_display_pipe`; programs timing, pixel format, DMA scanout address, and optional bridge/virtual connector hookup.
- Important symbols/config: `struct arcpgu_drm_private` owns `drm_device`, MMIO regs, `clk`, simple pipe, and fallback virtual connector. Register macros (`ARCPGU_REG_*`) and control bits define the HW ABI. Supported scanout formats are `RGB565`, `XRGB8888`, `ARGB8888`; default preferred mode is `640x480`, but `mode_config.max_*` is capped at `1920x1080`.
- Dependencies: DRM atomic/simple-kms helpers, GEM DMA framebuffer helpers, OF graph bridge discovery, reserved memory/DMA setup, and Linux clock framework. `arc_pgu_update()` depends on DMA GEM objects via `drm_fb_dma_get_gem_obj()`.
- Integration role: `arcpgu_load()` wires the device into DRM, discovers either an external bridge from DT or a simulated virtual connector, initializes mode config, and registers fbdev client with default `RGB565`. Probe/remove follow standard `devm_drm_dev_alloc` + `drm_dev_register` lifecycle.
- Risks/study notes: `arc_pgu_set_pxl_fmt()` linearly scans formats and does not `break`; safe here but slightly sloppy. `mode_config.max_*` and connector mode limits differ (`1920x1080` vs no-EDID modes up to `8192x8192`), so validity is split across layers. Clock setting happens after timing register programming and return value from `clk_set_rate()` is ignored. `ARGB8888` is treated like XRGB at HW control level, so alpha is scanout-only, not blended.

## `sources/bpf-next/drivers/gpu/drm/tiny/bochs.c`
- Purpose: DRM driver for bochs/qemu stdvga VBE DISPI devices, exposing a single virtual display pipeline backed by shmem shadow buffers copied into VRAM.
- Important symbols/config: `struct bochs_device` tracks MMIO/ioport access, framebuffer aperture, current mode geometry, and full DRM objects. Module params `modeset`, `defx`, `defy` influence enablement and fallback preferred mode. Hardware interface centers on `bochs_dispi_*()` and VBE register constants.
- Dependencies: PCI BAR probing, aperture eviction, optional EDID blob read from MMIO, GEM shmem shadow-plane helpers, vblank timer helpers, and fbdev shmem setup. Endianness support uses QEMU extension register block at `mmio+0x600`.
- Integration role: `bochs_hw_init()` claims/registers VRAM and DISPI control space; `bochs_kms_init()` builds plane/CRTC/encoder/connector objects; atomic plane updates copy only damage rectangles into mapped VRAM then program scanout offset/format.
- Risks/study notes: Mode validation is memory-based, not monitor-based. Shadow updates always scan out from VRAM offset 0, so partial copy correctness depends entirely on damage tracking and memcpy offsets. Endianness switching only supports `XRGB8888` and `BGRX8888`. EDID availability is opportunistic and bounded to the pre-VGA MMIO area.

## `sources/bpf-next/drivers/gpu/drm/tiny/cirrus-qemu.c`
- Purpose: DRM driver for QEMU/Xen-emulated Cirrus VGA, using direct VGA/Cirrus register programming plus shmem shadow buffers copied into VRAM.
- Important symbols/config: `struct cirrus_device` stores VRAM/MMIO mappings and a simple single-pipe DRM topology. Core hardware routines are `cirrus_mode_set()`, `cirrus_format_set()`, and `cirrus_pitch_set()`. Limits are hard-coded with `CIRRUS_MAX_PITCH` and `CIRRUS_VRAM_SIZE`.
- Dependencies: PCI resource mapping, VGA/Cirrus sequencer/CRTC/GFX register accessors, DRM atomic/shadow-plane helpers, vblank timer support, and fbdev shmem helpers.
- Integration role: Probe maps BAR0 as VRAM and BAR1 as MMIO, initializes mode config and pipeline, then registers the DRM device. Atomic updates reprogram format/pitch when framebuffer characteristics change and copy damaged regions into VRAM.
- Risks/study notes: The mode programming comment explicitly says it is minimal/emulation-oriented and likely insufficient for real hardware. Supported scanout formats are only `RGB565`, `RGB888`, and `XRGB8888`. Validation rejects pitches beyond both controller and VRAM capacity, but there is no EDID path; connector modes are synthetic up to configured maxima.

## `sources/bpf-next/drivers/gpu/drm/tiny/gm12u320.c`
- Purpose: DRM driver for the Grain Media GM12U320 USB projector, converting XRGB8888 shadow framebuffer updates into device-specific USB bulk-transfer frame blocks.
- Important symbols/config: `struct gm12u320_device` combines a simple display pipe with USB command/data buffers and a delayed-work based framebuffer update queue. Fixed mode is effectively `848x480`; real device width is `854`, requiring horizontal centering adjustment. `eco_mode` module param is pushed through vendor-specific misc requests.
- Dependencies: USB bulk endpoints, DRM simple-kms shadow-plane helpers, EDID fabrication, delayed work/mutex synchronization, and framebuffer CPU access helpers. Static command/block templates encode undocumented device protocol.
- Integration role: Probe only binds interface 0, allocates all 20 transfer blocks, configures eco mode, exposes a fixed VGA-style connector, and schedules updates via `gm12u320_fb_mark_dirty()`. Actual USB transmission occurs asynchronously in `gm12u320_fb_update_work()`.
- Risks/study notes: Driver is heavily protocol-template based; many command values are reverse-engineered. Update logic coalesces dirty rects per framebuffer, but transfer still sends all blocks every time. Copy path assumes XRGB8888 input and manually packs 24bpp. Comments note `iosys_map` abstraction is not used properly in some places.

## `sources/bpf-next/drivers/gpu/drm/tiny/hx8357d.c`
- Purpose: SPI DRM driver for HX8357D-based LCD panels built on the generic `mipi_dbi` helper stack.
- Important symbols/config: `struct hx8357d_device` wraps `mipi_dbi_dev` plus explicit plane/CRTC/encoder/connector objects. `hx8357d_crtc_helper_atomic_enable()` contains the controller init script, rotation-dependent MADCTL setup, and backlight enable. Fixed mode is `320x480` via `yx350hv15_mode`.
- Dependencies: SPI + GPIO `dc`, optional backlight, `drm_mipi_dbi_dev_init()`, DMA GEM fbdev helpers, and `DRM_MIPI_DBI_*` helper macro tables for most plane/connector behavior.
- Integration role: Probe allocates a DRM device, initializes the DBI bus, configures a fixed-size mode config, then manually assembles a standard primary-plane pipeline on top of mipi-dbi memory flush helpers.
- Risks/study notes: Initialization is mostly a literal command sequence with hard-coded timings/voltages. Rotation only changes address mode after power-on/reset path. Unlike some sibling drivers, no optional reset GPIO is acquired here; reset behavior depends on `mipi_dbi_poweron_conditional_reset()` and panel wiring.

## `sources/bpf-next/drivers/gpu/drm/tiny/ili9163.c`
- Purpose: SPI DRM driver for ILI9163 panels using the common mipi-dbi update path plus a panel-specific power/gamma init sequence.
- Important symbols/config: `struct ili9163_device` mirrors the common pattern. `ili9163_crtc_helper_atomic_enable()` programs gamma, frame rate, power/VCOM, pixel format, sleep exit, display on, and rotation-dependent `MIPI_DCS_SET_ADDRESS_MODE`; `ILI9163_MADCTL_BGR` is always set. Fixed mode is `128x160`.
- Dependencies: optional `reset` and `dc` GPIOs, optional backlight, `drm_mipi_dbi_dev_init()`, DRM DMA GEM/fbdev helpers, and generic `DRM_MIPI_DBI_*` plane/CRTC/connector macros.
- Integration role: Probe creates a fixed-resolution SPI connector pipeline and registers standard DRM clients. This is a straightforward specialization of the reusable mipi-dbi pipeline structure.
- Risks/study notes: Two controller-specific defines (`ILI9163_PWCTRLA`, `ILI9163_PWCTRLB`) exist but are unused in this file. No custom dirty/flush path exists, so performance and pixel conversion semantics come entirely from mipi-dbi helpers. Rotation handling is simple and always BGR.

## `sources/bpf-next/drivers/gpu/drm/tiny/ili9225.c`
- Purpose: DRM driver for ILI9225 panels with a custom 16-bit command/data protocol layered on top of `mipi_dbi`, including explicit dirty-rectangle flushing and rotation-aware address window programming.
- Important symbols/config: `ili9225_command()` sends 16-bit register payloads; `ili9225_fb_dirty()` computes rotated windows and chooses between zero-copy full-frame writes and converted staging buffer use. `ili9225_dbi_command()` overrides the default SPI command path to support 16-bit parameter transfers and 16-bit pixel bursts.
- Dependencies: SPI, reset/`rs` GPIOs, `drm_mipi_dbi_dev_init()`, DRM shadow-plane helpers, explicit format conversion (`mipi_dbi_buf_copy()`), and fixed mode `176x220`.
- Integration role: Probe initializes mipi-dbi then replaces `dbi->command` with `ili9225_dbi_command`, builds a fixed-size DRM pipeline, and relies on a custom plane atomic update hook to flush only merged damage.
- Risks/study notes: This file is less generic than other DBI drivers because the controller’s register model is 16-bit. Comments note that the init sequence is taken from an Arduino library because datasheet examples were inconsistent. `ili9225_fb_dirty()` bypasses copy only in narrow conditions (`dc` present, full-frame, no byte swap, non-XRGB8888).

## `sources/bpf-next/drivers/gpu/drm/tiny/ili9341.c`
- Purpose: SPI DRM driver for ILI9341 panels, using mipi-dbi helpers with a panel-specific initialization and rotation setup.
- Important symbols/config: `ili9341_crtc_helper_atomic_enable()` issues the display-off, power, timing, gamma, frame-rate, DDRAM, sleep-exit, display-on, and MADCTL rotation sequence. Mode is fixed at `240x320`.
- Dependencies: optional `reset`/`dc` GPIOs, optional backlight, `drm_mipi_dbi_dev_init()`, generic DRM mipi-dbi plane helpers, and DMA GEM fbdev support.
- Integration role: Standard mipi-dbi specialization: probe sets up DBI transport, fixed mode config, primary plane pipeline, then registers the device and client.
- Risks/study notes: Hard-coded controller settings are borrowed from prior panel driver lineage. Flush behavior is entirely delegated to helpers; no controller-specific dirty optimization exists. Rotation mapping differs from sibling panels, so cross-driver comparisons matter when studying MADCTL semantics.

## `sources/bpf-next/drivers/gpu/drm/tiny/ili9486.c`
- Purpose: DRM driver for ILI9486 panels, especially SPI-to-16-bit-parallel HATs like Waveshare/PiScreen, with a custom SPI command wrapper for 16-bit-expanded command/data traffic.
- Important symbols/config: `waveshare_command()` transforms 8-bit commands/params into big-endian 16-bit words for the bridge hardware and selectively keeps pixel writes in 16-bit mode. `ili9486_crtc_helper_atomic_enable()` performs the panel init and rotation-specific MADCTL programming. Fixed mode is `480x320`.
- Dependencies: optional reset/`dc` GPIOs, optional backlight, `mipi_dbi_spi_init()`, `drm_mipi_dbi_dev_init()`, and generic DBI DRM helpers. Driver disables DBI read commands (`dbi->read_commands = NULL`).
- Integration role: Probe overrides `dbi->command` with `waveshare_command`, creates the fixed-size DRM pipeline, and otherwise behaves like other DBI-backed tiny DRM drivers.
- Risks/study notes: The transport wrapper allocates a temporary 32-word buffer per command call and only handles small config payloads inline. Comments explain byte-swapping and 8-bit SPI controller constraints; this is a hardware-bridge-specific ABI quirk, not a generic ILI9486 requirement.

## `sources/bpf-next/drivers/gpu/drm/tiny/mi0283qt.c`
- Purpose: DRM driver for Multi-Inno MI0283QT/ILI9341-like panels with regulator support and a panel-specific init/rotation sequence.
- Important symbols/config: `struct mi0283qt_device` follows the standard mipi-dbi pipeline pattern. `mi0283qt_crtc_helper_atomic_enable()` is very similar to `ili9341.c` but uses different power/gamma constants and explicitly always reapplies rotation because of hardware reset behavior. Fixed mode is `320x240`.
- Dependencies: optional reset/`dc` GPIOs, required `power` regulator, optional backlight, `mipi_dbi_spi_init()`, `drm_mipi_dbi_dev_init()`, PM suspend/resume helpers, and DMA GEM/fbdev support.
- Integration role: Probe assembles a standard DBI-backed DRM pipeline, with system sleep support via `drm_mode_config_helper_suspend/resume`.
- Risks/study notes: The comment about PiTFT reset circuitry is important: address mode must be reapplied even when the display was not fully reset. This file is a close variant of ILI9341-family drivers, so studying diffs in init sequences is useful for panel bring-up.

## `sources/bpf-next/drivers/gpu/drm/tiny/panel-mipi-dbi.c`
- Purpose: Generic DRM driver for MIPI DBI-compatible SPI panels whose controller init sequence is supplied via firmware rather than hard-coded C tables.
- Important symbols/config: `panel_mipi_dbi_check_commands()` validates a custom binary format (`panel_mipi_dbi_magic`, version 1) containing command/parameter records and NOP-based sleep directives. `panel_mipi_dbi_get_mode()` derives fixed mode geometry from DT `panel-timing`, recording porch offsets into `dbidev->top_offset/left_offset`. `panel_mipi_dbi_get_format()` maps DT `"format"` strings to primary fourcc/bpp and always includes `XRGB8888` fallback support.
- Dependencies: firmware loading, DT `compatible`/`panel-timing`, power and IO regulators, optional reset and shared `dc` GPIO, mipi-dbi transport/helpers, and fbdev DMA helpers.
- Integration role: This is the reusable “configurable panel” counterpart to the hard-coded panel drivers. Probe loads firmware named after the first DT compatible plus `.bin`, initializes mipi-dbi, builds a fixed-mode pipeline, and selects the fbdev fourcc based on bpp.
- Risks/study notes: The firmware command format is part of the effective ABI; malformed arrays are rejected with bounds checks. `write-only` DT disables DBI reads. Mode validation is strict: only back porch and pixel clock may vary beyond width/height, and dimensions must fit 16-bit MIPI DCS coordinates.

## `sources/bpf-next/drivers/gpu/drm/tiny/pixpaper.c`
- Purpose: DRM SPI driver for a PIXPAPER color e-ink panel, manually translating XRGB8888 framebuffer content into the controller’s packed 2-bit-per-pixel wire format and issuing a long reverse-engineered init/update sequence.
- Important symbols/config: Large sets of `PIXPAPER_CMD_*` and register-field macros document the controller protocol, including many explicitly “unknown” values derived from userspace examples. `pixpaper_panel_hw_init()` serializes the complete power/config sequence. `pack_pixels_to_byte()` maps RGBA colors into 2-bit panel values using channel thresholds.
- Dependencies: SPI, `reset`/`busy`/`dc` GPIOs, GEM shmem shadow-plane helpers, fbdev shmem, and direct polling of a busy pin for pacing.
- Integration role: Probe performs low-level panel init before constructing a custom DRM pipeline with a fixed mode (`122x250` visible, `128`-wide controller buffer). Plane updates stream a full frame over SPI and then trigger power-on + refresh commands.
- Risks/study notes: Color mapping comments and code disagree: the comment says `00=White, 01=Black`, but the threshold logic appears to encode dark pixels as `00` and bright pixels as `01`; this deserves verification against actual panel semantics. Update path ignores damage and always pushes the entire frame. Busy-wait loops are synchronous and can be slow.

## `sources/bpf-next/drivers/gpu/drm/tiny/repaper.c`
- Purpose: DRM simple-kms driver for Pervasive Displays RePaper e-ink panels, implementing the vendor’s staged waveform update model with temperature-dependent timing.
- Important symbols/config: `struct repaper_epd` captures per-panel geometry, GPIOs, waveform staging state, channel-select tables, and cached `current_frame`. Core image transformation happens in `repaper_even_pixels()`, `repaper_odd_pixels()`, `repaper_all_pixels()`, and `repaper_one_line()`, which generate controller line buffers for stages `COMPENSATE`, `WHITE`, `INVERSE`, and `NORMAL`.
- Dependencies: SPI, multiple GPIO rails (`panel-on`, `border`, `discharge`, `reset`, `busy`), optional thermal zone, DRM simple display pipe shadow-plane helpers, mono conversion from XRGB8888, and model-specific mode/channel tables.
- Integration role: Probe selects behavior from DT/SPI model IDs, allocates line and current-frame buffers, builds a single fixed-mode connector+simple-pipe pipeline, and uses `repaper_fb_dirty()` to perform full-screen staged refreshes because partial updates are controller/state dependent.
- Risks/study notes: Update cost is high and temperature-sensitive; stage duration is multiplied using coarse thermal buckets. Partial mode only works after an initial clear/full update sequence. Several power-up delays are taken from userspace, and comments note datasheet mismatches. This file is the most waveform/state-machine-heavy of the group.

## `sources/bpf-next/drivers/gpu/drm/tiny/sharp-memory.c`
- Purpose: DRM driver for Sharp Memory LCDs over SPI, supporting mono framebuffer conversion and the panel’s special VCOM maintenance requirements.
- Important symbols/config: `struct sharp_memory_device` tracks mode, transfer buffer geometry, optional enable GPIO, and one of three VCOM strategies: software, external, or PWM. Transfer framing uses mode/address/dummy bit periods; `sharp_memory_set_tx_buffer_*()` prepares the on-wire layout, and `sharp_memory_spi_write()` bit-reverses every byte before transmission.
- Dependencies: SPI, optional enable GPIO, optional PWM, kthread support, GEM DMA shadow-plane helpers, mono conversion (`drm_fb_xrgb8888_to_mono()`), and DT property `"sharp,vcom-mode"`.
- Integration role: Probe derives the fixed display mode from OF/SPI match data, computes packed transmit pitch/size, starts VCOM generation if needed, builds a full DRM plane/CRTC/encoder/connector pipeline, and updates only dirty line ranges while expanding each dirty rect to whole lines.
- Risks/study notes: In software VCOM mode, a kthread periodically sends maintain-display packets and shares the transmit buffer/SPI bus via `tx_mutex`; this concurrency is central to correctness. Probe does not check `kthread_run()` failure explicitly. The driver always includes a full-frame tx buffer sized for the panel’s packed wire format, not raw pixels.

## `sources/bpf-next/drivers/gpu/drm/ttm/Makefile`
- Purpose: Kbuild manifest for the DRM TTM core library objects and optional test subtree.
- Important symbols/config: `ttm-y` lists the core object files compiled into `ttm.o`; `ttm-$(CONFIG_AGP)` conditionally adds `ttm_agp_backend.o`. `obj-$(CONFIG_DRM_TTM)` exports the aggregate module/object, while `obj-$(CONFIG_DRM_TTM_KUNIT_TEST)` descends into `tests/`.
- Dependencies: Build-time only; ties TTM feature coverage to `CONFIG_DRM_TTM`, `CONFIG_AGP`, and KUnit test enablement.
- Integration role: Defines the compilation unit boundary for the TTM subsystem within DRM and the hook for its KUnit tests.
- Risks/study notes: This file is the authoritative object list for subset-A TTM core presence; any source-level research of TTM symbols should align with this object ordering and config gating.

## `sources/bpf-next/drivers/gpu/drm/ttm/tests/Makefile`
- Purpose: Kbuild manifest for TTM KUnit test objects.
- Important symbols/config: When `CONFIG_DRM_TTM_KUNIT_TEST` is enabled, the build includes tests for device, pool, resource, TT, BO, BO validation, plus mock manager and shared helper objects.
- Dependencies: Entirely build/config driven by `CONFIG_DRM_TTM_KUNIT_TEST`; relies on the parent `ttm/tests/` directory being selected from the main TTM Makefile.
- Integration role: Declares the internal test surface for TTM components visible in this subset and shows that mock infrastructure is built alongside functional tests.
- Risks/study notes: The object list is useful for locating validated subsystems (`ttm_bo_validate`, pools, resources, TT, device lifecycle) but does not reveal test coverage depth by itself.
