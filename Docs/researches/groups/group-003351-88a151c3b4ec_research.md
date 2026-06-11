## `sources/bpf-next/drivers/staging/sm750fb/ddk750_reg.h`
- Purpose: central MMIO register map for Silicon Motion SM750/SM750LE display hardware. It defines register offsets plus bitfield masks/shifts for system control, clocks/PLLs, GPIO, interrupts, panel/CRT display pipes, video/alpha overlays, cursor, CSC, I2C, capture engines, DMA, and some SM750LE-only registers.
- Important symbols/configuration: `SYSTEM_CTRL`, `MISC_CTRL`, `GPIO_*`, `PANEL_*`, `CRT_*`, `CSC_*`, `I2C_*`, `ZV0_*`, `ZV1_*`, `DMA_*`, `DE_STATE1/2`, `DISPLAY_CONTROL_750LE`. `VALIDATION_CHIP` changes several PLL/clock definitions and some CRT expansion fields. The header also duplicates default I2C GPIO constants and adds SM750LE-specific GPIO register addresses.
- Dependencies: relies on `BIT()` and consumers that implement `peek32/poke32`; used by low-level init, software I2C, blanking, panning, accel reset, and likely DDK helpers.
- Integration role: this is the ABI contract between driver code and hardware. `sm750_hw.c` and `ddk750_swi2c.c` directly consume many of these macros.
- Risks: conditional macros change register semantics by build flag; some registers share offsets with alternate meanings (`I2C_STATUS`/`I2C_RESET`), so wrong access mode is easy; legacy aliases remain (`PANEL_HWC_COLOR_*` “Old Definitions”), increasing maintenance ambiguity; many fields are raw numeric masks with no helper accessors, so call sites can accidentally OR without clearing first.
- Study notes: read this by subsystem rather than top-to-bottom. Group the panel/CRT timing registers with `hw_sm750_crtc_set_mode()`, GPIO/I2C with `ddk750_swi2c.c`, and DE status bits with `hw_sm750*_de_wait()`.

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_swi2c.c`
- Purpose: bit-banged I2C master over SM750 GPIO pins, used when hardware I2C is absent or not used.
- Important symbols/configuration: static GPIO pin/register state (`sw_i2c_*`), low-level line drivers `sw_i2c_scl`, `sw_i2c_sda`, byte-level protocol helpers `sw_i2c_write_byte`, `sw_i2c_read_byte`, init paths `sm750_sw_i2c_init` and `sm750le_i2c_init`, public register helpers `sm750_sw_i2c_read_reg` and `sm750_sw_i2c_write_reg`.
- Dependencies: `ddk750_chip.h` for chip-type detection, `ddk750_reg.h` for GPIO register offsets, `ddk750_power.h` for `sm750_enable_gpio`, and `peek32/poke32` MMIO helpers.
- Integration role: `hw_sm750_inithw()` uses it on SM750LE to program an external DVI chip over GPIO-based I2C.
- Risks: all state is file-global, so concurrent users would race; no bus locking; `sw_i2c_ack()` is a stub, so reads do not actively ACK beyond comments claiming single-byte reads are fine; `sw_i2c_read_sda()` has suspicious logic `if ((gpio_dir & dir_mask) != ~dir_mask)` that is effectively always true for most widths; delay loop is CPU/bus-speed dependent and non-calibrated; write/read helpers ignore NACKs in higher-level read path.
- Study notes: the implementation uses open-drain behavior by switching GPIO direction rather than driving logic-high, which is the key hardware detail to remember.

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_swi2c.h`
- Purpose: public interface for the software I2C helper.
- Important symbols/configuration: default pins `DEFAULT_I2C_SCL`/`DEFAULT_I2C_SDA`; exported APIs `sm750_sw_i2c_init`, `sm750_sw_i2c_read_reg`, `sm750_sw_i2c_write_reg`.
- Dependencies: included by callers that want GPIO-I2C access; implementation lives in `ddk750_swi2c.c`.
- Integration role: small façade separating the rest of the driver from bit-bang details.
- Risks: header duplicates default-pin macros that also exist in `ddk750_reg.h`, so divergence is possible.
- Study notes: this file is intentionally thin; the real protocol behavior is entirely in the `.c`.

## `sources/bpf-next/drivers/staging/sm750fb/sm750.c`
- Purpose: main framebuffer PCI driver for SM750, wiring Linux fbdev callbacks, probe/remove, suspend/resume, mode setup, cursor/accel selection, and module-option parsing.
- Important symbols/configuration: global module settings `g_hwcursor`, `g_noaccel`, `g_nomtrr`, `g_dualview`, `g_fbmode[]`, `g_settings`; fb ops tables with and without accel/cursor; extra mode table `lynx750_ext`; core flows `lynxfb_ops_set_par`, `lynxfb_ops_check_var`, `lynxfb_set_fbinfo`, `lynxfb_pci_probe`, `sm750fb_setup`.
- Dependencies: Linux fbdev/pci/power APIs; local helpers from `sm750.h`, `sm750_accel.h`, `sm750_cursor.h`; hardware helpers such as `hw_sm750_map`, `hw_sm750_inithw`, `hw_sm750_crtc_set_mode`, `hw_sm750_output_set_mode`.
- Integration role: top-level policy/orchestration layer. It translates fbdev operations into SM750-specific CRTC/output/cursor/accel calls and owns device lifetime.
- Risks: several global settings are process/module-wide, not per-device; parser examples/documentation use comma-separated options, but `lynxfb_setup`/`sm750fb_setup` split on `:`; `lynxfb_ops_check_var()` calls `lynxfb_set_color_offsets(info)` instead of validating `var`, so checks are against current mode rather than requested mode; `sm750fb_set_drv()` has comments admitting half-framebuffer offset handling “need fix”; `sm750fb_framebuffer_release()` uses `framebuffer_release()` after `register_framebuffer()`, which is standard for `framebuffer_alloc`, but cleanup ordering is still worth reviewing with mappings/MTRR lifetime.
- Study notes: the important control flow is probe -> `sm750fb_setup` -> `hw_sm750_map` -> `hw_sm750_inithw` -> per-fb `lynxfb_set_fbinfo`; runtime mode changes route through `fb_check_var` and `fb_set_par`.

## `sources/bpf-next/drivers/staging/sm750fb/sm750.h`
- Purpose: shared driver-private types, enums, constants, and hardware-helper prototypes.
- Important symbols/configuration: panel/output topology enums (`sm750_pnltype`, `sm750_dataflow`, `sm750_channel`, `sm750_path`); device state structs `sm750_dev`, `lynxfb_par`, `lynxfb_crtc`, `lynxfb_output`, `lynx_accel`, `lynx_cursor`; clock helper `ps_to_hz`; defaults like `DEFAULT_SM750_CHIP_CLOCK`, `SM750LE_REVISION_ID`, `FB_ACCEL_SMI`.
- Dependencies: Linux fbdev/pci/spinlock types; consumers across all SM750 source files.
- Integration role: defines the internal object model used by the probe path, fbdev layer, accel engine, and cursor code.
- Risks: some fields are loosely typed integers where enums/bitmasks would be safer (`paths`, `channel`, `hw_cursor`); `ps_to_hz()` assumes nonzero picoseconds; `lynxfb_crtc.channel` is an `int` even though comments say it maps to register field values.
- Study notes: understanding `sm750_dev` plus `lynxfb_par` is enough to follow most of the SM750 driver.

## `sources/bpf-next/drivers/staging/sm750fb/sm750_accel.c`
- Purpose: implementation of 2D acceleration primitives against the DE/DPR register interface.
- Important symbols/configuration: low-level MMIO helpers `write_dpr`, `read_dpr`, `write_dp_port`; setup `sm750_hw_de_init`; format programming `sm750_hw_set2dformat`; drawing ops `sm750_hw_fillrect`, `sm750_hw_copyarea`, `sm750_hw_imageblit`; transparency preservation via `de_get_transparency`.
- Dependencies: register definitions from `sm750_accel.h`; function pointers and MMIO bases from `struct lynx_accel`; `de_wait()` callback provided by `sm750_hw.c`.
- Integration role: backing implementation for fbdev accelerated ops in `sm750.c`.
- Risks: host blit path casts arbitrary source pointers to `unsigned int *`, which assumes alignment and native endianness; no explicit barriers beyond `writel`; `sm750_hw_copyarea()` waits after programming base/pitch/window but before source/dest/dimension, so ordering is subtle; unsupported image depths fall back in caller, not here.
- Study notes: copy direction handling is the key correctness logic; follow overlap cases before reading the register writes.

## `sources/bpf-next/drivers/staging/sm750fb/sm750_accel.h`
- Purpose: 2D engine register definitions and accel function prototypes.
- Important symbols/configuration: ROP codes `HW_ROP2_COPY`/`HW_ROP2_XOR`; DE base/data-port address layouts; all DE register offsets and masks (`DE_CONTROL`, `DE_PITCH`, `DE_STRETCH_FORMAT`, etc.); direction macros `TOP_TO_BOTTOM`, `RIGHT_TO_LEFT`; public accel APIs.
- Dependencies: uses `BIT()` and Linux integer types; consumed by `sm750_accel.c` and setup code in `sm750_hw.c`/`sm750.c`.
- Integration role: companion hardware contract for the accel implementation, separate from the broader `ddk750_reg.h`.
- Risks: comments/documentation are partly stale or typoed (`sm750_hm_copyarea`, malformed comment markers in imageblit docs); many operations require byte-to-pixel conversion at call sites, which is easy to misuse.
- Study notes: `DE_CONTROL` is the most important register in this file; nearly every accel op is a different composition of its command and mode bits.

## `sources/bpf-next/drivers/staging/sm750fb/sm750_cursor.c`
- Purpose: hardware cursor programming for SM750-family display channels.
- Important symbols/configuration: cursor register offsets local to per-channel cursor MMIO window (`HWC_ADDRESS`, `HWC_LOCATION`, `HWC_COLOR_*`); exported routines for enable/disable, size, position, color, and cursor bitmap upload (`sm750_hw_cursor_set_data`, `sm750_hw_cursor_set_data2`).
- Dependencies: `struct lynx_cursor` from `sm750.h`, fb cursor ROP constants, MMIO write helpers.
- Integration role: used by `lynxfb_ops_cursor()` and initialization code in `sm750.c`.
- Risks: `poke32` macro depends on a local variable named `cursor`; `sm750_hw_cursor_set_data2()` line-wrap logic uses `if (!(i & (pitch - 1)))`, which appears inconsistent with the first implementation’s end-of-row test and may advance rows incorrectly; no bounds checks against `cursor->max_w/max_h` inside data upload functions.
- Study notes: the cursor bitmap is stored in 2-bit-per-pixel hardware format, and the conversion from fb cursor mask/color bits is the main thing to understand.

## `sources/bpf-next/drivers/staging/sm750fb/sm750_cursor.h`
- Purpose: public prototypes for hardware cursor helpers.
- Important symbols/configuration: declarations for enable/disable, size/position, color, and the two data upload routines.
- Dependencies: requires `struct lynx_cursor` and kernel integer types from including translation units.
- Integration role: small interface layer between fbdev cursor handling and low-level cursor MMIO programming.
- Risks: no comments distinguishing `set_data` versus `set_data2`, so callers must know which encoding they need.
- Study notes: actual register semantics live in the `.c`; this header is a minimal export surface.

## `sources/bpf-next/drivers/staging/sm750fb/sm750_hw.c`
- Purpose: low-level hardware management for mapping resources, initializing clocks/outputs, programming timing registers, blanking, panning, and accel reset/wait.
- Important symbols/configuration: global `mmio750`; resource mapping `hw_sm750_map`; chip init `hw_sm750_inithw`; output routing `hw_sm750_output_set_mode`; mode validation/programming `hw_sm750_crtc_check_mode`, `hw_sm750_crtc_set_mode`; palette programming, blanking, accel init, DE wait loops, display panning.
- Dependencies: Linux PCI/MMIO APIs, `ddk750.h` helpers (`ddk750_init_hw`, `ddk750_get_vm_size`, `ddk750_set_mode_timing`, `ddk750_set_logical_disp_out`), software I2C helpers, register macros from `ddk750_reg.h`/`sm750_accel.h`.
- Integration role: this is the hardware backend behind the fbdev policy layer in `sm750.c`.
- Risks: `hw_sm750_crtc_set_mode()` appears to swap sync polarities by assigning vertical from `FB_SYNC_HOR_HIGH_ACT` and horizontal from `FB_SYNC_VERT_HIGH_ACT`; panel/CRT display control pixel-format programming uses OR without clearing previous format bits; `hw_sm750_pan_display()` ORs the new framebuffer address into the existing register instead of replacing address bits; `hw_sm750_map()` hardcodes MMIO size to `SZ_2M`; SM750LE DVI init is board-specific and assumes CH7301 presence via one register probe.
- Study notes: the most important runtime split is SM750LE versus non-LE; that affects blanking, DE wait registers, output enable, and DVI/I2C setup.

## `sources/bpf-next/drivers/staging/vc04_services/Kconfig`
- Purpose: top-level Kconfig entry for staging vc04 services, gated by `BCM_VIDEOCORE`.
- Important symbols/configuration: only includes `drivers/staging/vc04_services/bcm2835-audio/Kconfig` when `BCM_VIDEOCORE` is enabled.
- Dependencies: kernel Kconfig infrastructure and the `BCM_VIDEOCORE` symbol defined elsewhere.
- Integration role: simple menu wiring so the bcm2835 audio staging driver is only visible on VideoCore-capable builds.
- Risks: none in code; behavior entirely depends on external symbol definition.
- Study notes: this directory currently exposes only the audio subdriver in the provided subset.

## `sources/bpf-next/drivers/staging/vc04_services/Makefile`
- Purpose: top-level build rule for vc04 staging services.
- Important symbols/configuration: builds `bcm2835-audio/` when `CONFIG_SND_BCM2835` is enabled.
- Dependencies: kernel kbuild and the child directory Makefile.
- Integration role: build glue between Kconfig selection and object compilation.
- Risks: none visible.
- Study notes: the parent directory itself produces no direct object, only delegates.

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/Kconfig`
- Purpose: Kconfig definition for the Raspberry Pi/BCM2835 audio driver.
- Important symbols/configuration: `config SND_BCM2835`, tristate; depends on `(ARCH_BCM2835 || COMPILE_TEST) && SND`; selects `SND_PCM` and `BCM2835_VCHIQ` when `HAS_DMA`.
- Dependencies: ALSA core config and VideoCore/VCHIQ stack.
- Integration role: enables the whole `snd-bcm2835` driver subtree and its firmware-transport dependency.
- Risks: `select BCM2835_VCHIQ if HAS_DMA` hardwires transport availability rather than using a stronger dependency, so misconfiguration interactions need checking outside this subset.
- Study notes: help text makes the firmware/VCHIQ architecture explicit: audio is not direct hardware programming but messaging to VideoCore.

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/Makefile`
- Purpose: kbuild rules for the bcm2835 ALSA driver.
- Important symbols/configuration: aggregates `bcm2835.o bcm2835-ctl.o bcm2835-pcm.o bcm2835-vchiq.o` into `snd-bcm2835.o` under `CONFIG_SND_BCM2835`.
- Dependencies: kernel kbuild and the listed source files.
- Integration role: defines the module composition, showing the driver is split into probe/card management, controls, PCM ops, and VCHIQ transport.
- Risks: none visible.
- Study notes: useful map of the source layout.

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/bcm2835-ctl.c`
- Purpose: ALSA mixer/control implementation for volume, mute, destination, and HDMI IEC958 status.
- Important symbols/configuration: control ranges `CTRL_VOL_MAX`/`CTRL_VOL_MIN`; core handlers `snd_bcm2835_ctl_info/get/put`; SPDIF handlers `snd_bcm2835_spdif_*`; control arrays `snd_bcm2835_ctl` and `snd_bcm2835_spdif`; public registration helpers `snd_bcm2835_new_headphones_ctl`, `snd_bcm2835_new_hdmi_ctl`.
- Dependencies: ALSA control API, `bcm2835.h`, and transport-side `bcm2835_audio_set_ctls`.
- Integration role: bridges userspace mixer changes to per-stream firmware control updates by iterating `chip->alsa_stream[]`.
- Risks: `PCM_PLAYBACK_DEVICE` support exists in handlers but no visible control entry exposes it in `snd_bcm2835_ctl[]`; control update fan-out stops on first failing substream; control setters hold `audio_mutex` while calling into firmware update path, so latency/errors from transport happen under chip lock.
- Study notes: HDMI differs from headphones mainly by adding IEC958 controls on top of the shared volume/mute mixer.

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/bcm2835-pcm.c`
- Purpose: ALSA PCM playback implementation, including open/close, prepare, trigger, pointer, indirect transfer, and GPU completion accounting.
- Important symbols/configuration: playback hardware caps `snd_bcm2835_playback_hw` and SPDIF variant; completion handler `bcm2835_playback_fifo`; open path `snd_bcm2835_playback_open_generic`; prepare `snd_bcm2835_pcm_prepare`; indirect DMA-style transfer via `snd_pcm_indirect_playback_transfer`; trigger/pointer ops; `snd_bcm2835_new_pcm`.
- Dependencies: ALSA PCM core/indirect helpers, `bcm2835.h`, transport callbacks `bcm2835_audio_*`.
- Integration role: converts ALSA playback semantics into VCHIQ-backed buffered writes to VideoCore firmware.
- Risks: SPDIF open disallows any other already-open stream via `if (spdif && chip->opened)`, which is intentionally restrictive but easy to miss; `runtime->delay` interpolation assumes playback rate and wall clock stay close enough; `bcm2835_playback_fifo()` treats completion bytes `>= buffer_size` as XRUN/stop, so bad firmware accounting can force stream teardown; only `U8` and `S16_LE` are exposed for normal playback.
- Study notes: the data path is indirect, not DMA-to-hardware: ALSA buffer -> `snd_pcm_indirect_*` -> `bcm2835_audio_write()` -> VCHIQ messages/bulk transfer.

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/bcm2835-vchiq.c`
- Purpose: firmware transport layer between ALSA stream objects and the VideoCore audio service over VCHIQ.
- Important symbols/configuration: per-stream transport state `struct bcm2835_audio_instance`; module param `force_bulk`; message send helpers `bcm2835_audio_send_msg*`; callback `audio_vchi_callback`; service lifetime helpers `vc_vchi_audio_init/deinit`; public operations `bcm2835_audio_open/close/set_ctls/set_params/start/stop/drain/write`.
- Dependencies: Raspberry Pi VCHIQ APIs, completion/mutex primitives, `vc_vchi_audioserv_defs.h`, `bcm2835.h`.
- Integration role: this is the actual backend used by PCM/control code; it serializes firmware requests and handles completion notifications that drive ALSA period progress.
- Risks: `bcm2835_audio_write()` reuses `status` across a multi-message loop and only checks the final send result; if an earlier queued message failed but a later one succeeded, error reporting would be wrong; timeouts are hardcoded to 10 seconds; callback assumes only `RESULT` and `COMPLETE` matter; `bcm2835_audio_drain()` is explicitly marked as not working as expected.
- Study notes: peer-version negotiation decides between bulk transfer and chunked kernel messages (`max_packet` 0 vs 4000), which is central to throughput behavior.

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/bcm2835.c`
- Purpose: top-level ALSA/VCHIQ driver probe logic and child card construction for HDMI/headphones variants.
- Important symbols/configuration: module params `enable_hdmi`, `enable_headphones`, `num_channels`; devres-managed VCHIQ context helpers; `struct bcm2835_audio_driver` descriptors for HDMI and headphones; child creation `snd_add_child_device`; channel distribution logic `snd_add_child_devices`; VCHIQ probe `snd_bcm2835_alsa_probe`; empty PM stubs.
- Dependencies: VCHIQ bus framework, ALSA card APIs, local PCM/control/VCHIQ helpers.
- Integration role: binds the driver to the `bcm2835-audio` VCHIQ device, creates a shared VCHIQ context, then registers one or more ALSA cards/devices according to module parameters.
- Risks: `num_channels` is redistributed across enabled child devices using a simple remainder scheme; global `num_channels` is rewritten on invalid input; `dev_set_drvdata(dev, chip)` in `snd_add_child_device()` will be overwritten if multiple child devices are added on the same parent device, so only the last chip remains as driver data; PM callbacks are stubs.
- Study notes: the file models HDMI and headphones as separate logical audio drivers sharing one parent transport context.

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/bcm2835.h`
- Purpose: shared internal header for bcm2835 ALSA/VCHIQ driver state and APIs.
- Important symbols/configuration: `MAX_SUBSTREAMS`, mute enums, volume conversion macros `alsa2chip`/`chip2alsa`, `CHIP_MIN_VOLUME`, route/control enums, core structs `bcm2835_vchi_ctx`, `bcm2835_chip`, `bcm2835_alsa_stream`, and function prototypes.
- Dependencies: ALSA core/PCM/indirect headers and Raspberry Pi VCHIQ types.
- Integration role: common contract across probe, control, PCM, and VCHIQ transport files.
- Risks: `alsa2chip` uses `uint`, which depends on available typedefs from included headers; `opened` is a bitmask but not typed as such; prototype `bcm2835_audio_retrieve_buffers()` is declared but not implemented in the provided subset.
- Study notes: `bcm2835_chip` owns user-visible controls and open-stream bookkeeping; `bcm2835_alsa_stream` carries per-substream runtime state plus transport instance.

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/vc_vchi_audioserv_defs.h`
- Purpose: wire-format definitions for host<->VideoCore audio service messaging.
- Important symbols/configuration: protocol versions `VC_AUDIOSERV_MIN_VER`/`VC_AUDIOSERV_VER`; write cookies; message type enum `vc_audio_msg_type`; payload structs for config/control/open/close/start/stop/write/result/complete; envelope `struct vc_audio_msg`.
- Dependencies: VCHIQ FourCC macro and kernel integer types; consumed by `bcm2835-vchiq.c`.
- Integration role: defines the firmware ABI the transport layer serializes onto VCHIQ.
- Risks: comments are repetitive and not very descriptive; protocol structs assume packed-compatible layout by convention but no explicit packing attributes are visible here; changing enum order would break compatibility.
- Study notes: `VC_AUDIO_MSG_TYPE_COMPLETE` plus write cookies is how the firmware reports bytes consumed back to ALSA.

## `sources/bpf-next/drivers/staging/vme_user/Kconfig`
- Purpose: Kconfig menu for the staging VME bridge framework and related drivers.
- Important symbols/configuration: root `VME_BUS` gated on `PCI`; bridge drivers `VME_TSI148` and `VME_FAKE`; user-space access driver `VME_USER`.
- Dependencies: generic Kconfig symbols like `PCI`, `HAS_DMA`.
- Integration role: exposes the framework, a real bridge implementation, a fake bridge for development, and a userspace-facing VME access module.
- Risks: none in code; the staging status means broader maturity concerns exist, but not visible here.
- Study notes: `VME_BUS` only enables the framework; `VME_USER` is a separate consumer driver, not implied by enabling the bus.

## `sources/bpf-next/drivers/staging/vme_user/Makefile`
- Purpose: kbuild rules for VME staging objects.
- Important symbols/configuration: builds `vme.o` with `CONFIG_VME_BUS`, `vme_user.o` with `CONFIG_VME_USER`, `vme_tsi148.o` with `CONFIG_VME_TSI148`, and `vme_fake.o` with `CONFIG_VME_FAKE`.
- Dependencies: kernel kbuild and the corresponding source files outside this prompt subset.
- Integration role: maps the Kconfig choices into compiled objects/modules.
- Risks: none visible.
- Study notes: confirms the framework/bridge/user split reflected in `Kconfig`.
