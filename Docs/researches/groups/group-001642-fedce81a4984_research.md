## `sources/bpf-next/drivers/gpu/drm/gma500/intel_gmbus.c`
- Purpose: implements Intel GMBUS/I2C transport for gma500, with both hardware GMBUS (`gmbus_xfer`) and GPIO bit-banged fallback (`intel_i2c_quirk_xfer`, `intel_gpio_create`); `gma_intel_setup_gmbus()` allocates one adapter per port and `gma_intel_teardown_gmbus()` unregisters them.
- Key symbols/config: `_wait_for`/`wait_for` poll MMIO status; `GMBUS_REG_READ/WRITE` indirect through `dev_priv->gmbus_reg`; `intel_gmbus.reg0` stores port + speed (`GMBUS_RATE_100KHZ` default, changed by `gma_intel_gmbus_set_speed()`); fallback GPIO pin mapping is hardcoded in `map_pin_to_reg`.
- Dependencies/integration/risks: depends on Linux I2C core, DRM logging, and register/macros from `psb_drv.h`/`psb_intel_reg.h`; Oaktrail/Poulsbo setup calls this during chip init. Notable risks: setup currently force-creates `force_bit` for every bus (`XXX force bit banging until GMBUS is fully debugged`), so hardware GMBUS is effectively bypassed from the start; timeout fallback allocates adapters lazily and error cleanup must match ownership exactly.

## `sources/bpf-next/drivers/gpu/drm/gma500/intel_i2c.c`
- Purpose: generic GPIO-backed I2C adapter for the driver, used for DDC/control paths outside GMBUS; `gma_i2c_create()` registers a bit-banged bus and `gma_i2c_destroy()` tears it down.
- Key symbols/config: `struct gma_i2c_chan` carries `drm_dev`, GPIO register, and `i2c_algo_bit_data`; line control uses `set_clock/set_data/get_clock/get_data`; timing is `I2C_RISEFALL_TIME`/`algo.udelay = 20`, timeout `usecs_to_jiffies(2200)`.
- Dependencies/integration/risks: depends on MMIO `REG_READ/WRITE` from `psb_drv.h` and Linux I2C bit-algo; used by LVDS/DDC code. Study note: this preserves GPIO pull-up-disable bits in software on each write, which is a common hardware quirk pattern repeated elsewhere.

## `sources/bpf-next/drivers/gpu/drm/gma500/mid_bios.c`
- Purpose: reads MID/Oaktrail platform firmware data: fuse settings, PCI revision ID, and GCT/VBT panel data; `mid_chip_setup()` is the public entry point.
- Key symbols/config: `mid_get_fuse_settings()` probes root PCI config windows for MIPI/LVDS fuse state and SKU-derived `core_freq`; `mid_get_vbt_data_*()` parse revision-specific `$GCT` layouts into `dev_priv->gct_data`; `mid_get_vbt_data()` dispatches by `mid_vbt_header.revision`.
- Dependencies/integration/risks: depends on PCI config access, `ioremap`/`memcpy_fromio`, and layout types from `oaktrail.h`; Oaktrail setup uses this before output init. Visible risk: `mid_get_vbt_data_r10()` allocates `panel_count` entries but only copies `sizeof(*gct)` bytes from IO, so only the first record is read before indexing `gct[vbt.primary_panel_idx]`; comments also acknowledge missing `ioremap` failure discipline and split-by-type cleanup.

## `sources/bpf-next/drivers/gpu/drm/gma500/mid_bios.h`
- Purpose: minimal declaration header exposing `mid_chip_setup()` to platform setup code.
- Key symbols/config: forward declaration of `struct drm_device`; single extern for `mid_chip_setup`.
- Dependencies/integration/risks: used by Oaktrail device init; no local policy beyond interface exposure.

## `sources/bpf-next/drivers/gpu/drm/gma500/mmu.c`
- Purpose: implements SGX-side MMU/page-directory management for PSB/GMA500: driver init/takedown, page directory/context programming, PTE insertion/removal, and cache/TLB flushes.
- Key symbols/config: `psb_mmu_driver_init()` sets `bif_ctrl`, `needs_tlbflush`, optional `clflush` capability; `psb_mmu_alloc_pd()` builds a page directory plus dummy PT/page for invalid mappings; `psb_mmu_insert_pages()`, `psb_mmu_insert_pfn_sequence()`, `psb_mmu_remove_*()` manipulate PTs under `rw_semaphore` + spinlock; `psb_mmu_flush()` and `psb_mmu_flush_pd_locked()` hit SGX BIF control registers.
- Dependencies/integration/risks: tightly coupled to SGX MMIO macros in `psb_drv.h`, page APIs, and x86 `cpuid`/`clflush`; `psb_drv.c` creates default and page-fault PDs, maps stolen memory, and binds contexts 0/1. Study risks: lock ordering is subtle (`sem` before page-table spinlock); code uses `kmap_atomic`/`kmap_local_page` mixtures and manual PT lifetime accounting (`pt->count`) so underflow/leak bugs would be serious.

## `sources/bpf-next/drivers/gpu/drm/gma500/mmu.h`
- Purpose: declares MMU driver/data structures and public MMU operations.
- Key symbols/config: `psb_mmu_driver` holds synchronization, flush state, default PD, clflush parameters, and backpointer to `drm_device`; `psb_mmu_pd`/`psb_mmu_pt` model page directories and page tables.
- Dependencies/integration/risks: included by core driver/private header; the comments document the intended lock hierarchy, which matters for reading `mmu.c`.

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail.h`
- Purpose: Oaktrail/MID hardware schema header: panel timing/GCT binary layouts, HDMI device state, and Oaktrail-specific function declarations.
- Key symbols/config: packed structs `oaktrail_timing_info`, `gct_r0/r1/r10`, `oaktrail_gct_data` mirror firmware binary tables; `oaktrail_hdmi_dev` stores PCI/MMIO pointers and saved HDMI register state.
- Dependencies/integration/risks: parsed by `mid_bios.c`, consumed by LVDS/Oaktrail display code, and used as ABI-like memory layouts. Study note: packed bitfields are compiler/layout sensitive, so this header is important for binary compatibility review.

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_crtc.c`
- Purpose: Oaktrail-specific CRTC helper implementation: PLL search, DPMS, mode programming, and plane base setup for LVDS/MIPI/SDVO/HDMI cases.
- Key symbols/config: `mrst_limits[]`, `oaktrail_m_converts[]`, `mrst_limit()` and the two PLL search helpers drive clock programming; `oaktrail_crtc_dpms()` toggles DPLL/pipe/plane and rewrites FIFO watermark registers; `oaktrail_crtc_mode_set()` programs timing registers, scaling behavior, DPLL, pipe, and plane; `oaktrail_pipe_set_base()` sets stride/surface/format from framebuffer metadata.
- Dependencies/integration/risks: depends on runtime power wrappers, `psb_offset` register maps, and HDMI helpers for the HDMI-specialized path; exported as `oaktrail_helper_funcs` and selected via `oaktrail_chip_ops`. Risk/study note: MIPI short-circuits before PLL programming, so that path must be understood with encoder-side code; watermark values are hardcoded from EMGD comments rather than derived.

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_device.c`
- Purpose: Oaktrail platform wiring layer: output init, backlight control, suspend/resume register save/restore, display island power gating, register map selection, and `psb_ops` definition.
- Key symbols/config: `oaktrail_output_init()` enables LVDS, HDMI, SDVO; `oaktrail_backlight_init()` and `oaktrail_set_brightness()` compute PWM from `core_freq`; `oaktrail_save_display_registers()`/`oaktrail_restore_display_registers()` capture pipe/palette/LVDS/overlay/DPST state; `oaktrail_chip_ops` binds all chip hooks.
- Dependencies/integration/risks: depends on `mid_chip_setup()`, GMBUS, HDMI setup, and many register macros; selected in PCI ID table for Oaktrail devices. Risks: output init logs “DSI is not supported” instead of handling MIPI despite MID fuse logic, and save/restore logic is heavily register-sequence dependent.

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_hdmi.c`
- Purpose: Oaktrail HDMI encoder/connector support, including DPLL programming, HDMI block init/reset, DPMS, mode validation/detection, save/restore, and connector registration.
- Key symbols/config: raw HDMI MMIO offsets/macros dominate this file; `oaktrail_crtc_hdmi_mode_set()` is the main pipe-B-only mode programming path; `oaktrail_hdmi_find_dpll()` derives `np/nr/nf`; `oaktrail_hdmi_setup()` discovers HDMI PCI device `8086:080d`, enables it, maps MMIO, and initializes HDMI I2C.
- Dependencies/integration/risks: integrated by Oaktrail chip setup and encoder registration; depends on the separate HDMI I2C file for DDC/EDID and on `oaktrail_hdmi_dev` from `oaktrail.h`. Visible risks: EDID path currently falls back to a built-in `raw_edid` regardless of actual hardware (`FIXME` left in place), connector `.destroy` is empty, and many magic register constants lack symbolic explanation.

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_hdmi_i2c.c`
- Purpose: dedicated HDMI controller I2C adapter driven by HDMI block interrupts, primarily for EDID reads.
- Key symbols/config: `struct hdmi_i2c_dev` tracks current message, completion, and status; `oaktrail_hdmi_i2c_access()` enables HDMI I2C, installs IRQ bits, and dispatches to `xfer_read()`/`xfer_write()`; ISR `oaktrail_hdmi_i2c_handler()` services buffer-full and transaction-done conditions; fixed adapter number is `3`.
- Dependencies/integration/risks: depends on `oaktrail_hdmi_dev->regs` MMIO from HDMI setup and uses `request_irq()` on the HDMI PCI device IRQ; `oaktrail_hdmi_get_modes()` in the HDMI file looks up adapter 3. Risks: write transfers are stubbed out; `xfer_read()` loops on completion timeout without checking a failure path; adapter is a global static object, so multi-device reentrancy is limited by design.

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_lvds.c`
- Purpose: Oaktrail LVDS encoder/connector implementation with panel power, scaling/pfit control, configuration-mode discovery from GCT/VBT/EDID, and LVDS connector creation.
- Key symbols/config: `oaktrail_lvds_set_power()` manipulates `PP_CONTROL/PP_STATUS`; `oaktrail_lvds_mode_set()` configures LVDS port and panel fitter based on scaling property; `oaktrail_lvds_get_configuration_mode()` translates `dev_priv->gct_data.DTD` into a DRM mode; `oaktrail_lvds_init()` builds connector/encoder and probes EDID.
- Dependencies/integration/risks: depends on MID GCT data from `mid_bios.c`, fallback LPC I2C from `oaktrail_lvds_i2c.c`, and generic LVDS connector helpers from `psb_intel_lvds_*`. Study notes: connector DDC is assigned late because the code probes multiple buses; mode sourcing priority is EDID, then GCT/VBT-derived fixed mode.

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_lvds_i2c.c`
- Purpose: bit-banged LVDS DDC bus over LPC GPIO on Atom E6xx/Oaktrail, used when standard DDC access is unavailable.
- Key symbols/config: hardcoded LPC GPIO register block offsets (`RGIO`, `RGLVL`, etc.), clock/data lines on `GPIOSUS[3]/[4]`, and per-line helpers `get_*`/`set_*`; `oaktrail_lvds_i2c_init()` returns a `gma_i2c_chan` with `udelay = 100`.
- Dependencies/integration/risks: depends on `dev_priv->lpc_gpio_base` discovered in `psb_drv.c`; used as fallback in `oaktrail_lvds_init()`. Risk: direct I/O port programming is very platform-specific and there is no explicit destroy helper in this file; callers must route cleanup through `gma_i2c_destroy()`.

## `sources/bpf-next/drivers/gpu/drm/gma500/opregion.c`
- Purpose: ACPI OpRegion support for Intel graphics firmware interaction, especially ASLE backlight events and ACPI mailbox readiness.
- Key symbols/config: defines OpRegion mailbox layouts (`opregion_header`, `opregion_acpi`, `opregion_asle`) and setup offsets; `psb_intel_opregion_setup()` maps the OpRegion from PCI config `ASLS`; `psb_intel_opregion_init()` enables ACPI readiness and notifier registration; `psb_intel_opregion_asle_work()` handles ASLE backlight requests via `gma_backlight_set()`.
- Dependencies/integration/risks: depends on ACPI, workqueues, PCI config, and pipe event enabling from IRQ code; core load/unload calls setup/init/fini, and ASLE interrupts schedule deferred work. Visible risk: several ASLE macro blocks are duplicated verbatim; functionality is partial, with only backlight handling implemented.

## `sources/bpf-next/drivers/gpu/drm/gma500/opregion.h`
- Purpose: conditional public interface for OpRegion support, compiling to no-op stubs when `CONFIG_ACPI` is disabled.
- Key symbols/config: exposes `psb_intel_opregion_{setup,init,fini,enable_asle,asle_intr}`.
- Dependencies/integration/risks: lets callers avoid `#ifdef` noise; no substantive logic beyond ACPI gating.

## `sources/bpf-next/drivers/gpu/drm/gma500/power.c`
- Purpose: driver power-management glue around runtime PM and suspend/resume sequencing for display and PCI state.
- Key symbols/config: `gma_power_init()` stores APM/OSPM bases, calls chip PM hook, and currently pins runtime PM on with `pm_runtime_get()`; `gma_power_suspend()/resume()` combine IRQ handling, display save/restore, PCI save/restore, and GTT/GEM resume; `gma_power_begin()/end()` are the standard wrappers around hardware access.
- Dependencies/integration/risks: used broadly across display code before MMIO access; chip-specific hooks come from `psb_ops`. Important risk: file comments explicitly say runtime PM support is broken and works around it by permanently holding a PM reference until unload.

## `sources/bpf-next/drivers/gpu/drm/gma500/power.h`
- Purpose: public header for the power-management helpers.
- Key symbols/config: declares init/uninit, suspend/resume entry points, and `gma_power_begin()/end()`.
- Dependencies/integration/risks: included by most MMIO-touching files to guard register access.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_device.c`
- Purpose: Poulsbo-specific platform glue: output init, backlight setup, PM init, register save/restore, register map, and `psb_chip_ops`.
- Key symbols/config: `psb_backlight_setup()` computes PWM from VBT backlight info (`dev_priv->lvds_bl`); `psb_init_pm()` tweaks SGX clock gating; `psb_save_display_registers()`/`psb_restore_display_registers()` walk CRTCs/connectors through helper callbacks rather than hardcoding Oaktrail-style register lists.
- Dependencies/integration/risks: selected by the PCI table for Poulsbo devices; setup uses GMBUS, OpRegion init, BIOS parsing, and generic Intel LVDS/SDVO init. Study note: compared with Oaktrail, this file relies more on generic display helper paths and less on custom pipe sequences.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_device.h`
- Purpose: narrow header exporting the Poulsbo clock-function table symbol.
- Key symbols/config: `extern const struct gma_clock_funcs psb_clock_funcs;`
- Dependencies/integration/risks: used by the generic display code/chip ops assembly; no extra behavior.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_drv.c`
- Purpose: main DRM PCI driver: device-ID dispatch, load/unload, MMIO mapping, MMU/GTT/GEM bring-up, modeset init, IRQ setup, power integration, and module registration.
- Key symbols/config: `pciidlist[]` maps device IDs to `psb_chip_ops`/`oaktrail_chip_ops`/`cdv_chip_ops`; `psb_driver_load()` is the core bring-up path; `psb_driver_unload()` unwinds BIOS, MMU, GTT, mappings, and power; `psb_spank()` resets SGX; `psb_do_init()` programs BIF/GTT state.
- Dependencies/integration/risks: central integrator for nearly every file in this subset, especially `psb_drv.h` private state, power, OpRegion, MMU, chip ops, and modesetting helpers. Visible risks: error unwinding is long and stateful; MRST/Oaktrail auxiliary/LPC PCI discovery is platform-specific; some resources are conditionally aliased (`aux_reg = vdc_reg`) so teardown must avoid double-unmap.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_drv.h`
- Purpose: core private header defining driver-wide constants, register helpers, per-device private state, save-state structs, GMBUS structs, chip-ops interface, and many cross-file declarations.
- Key symbols/config: `struct drm_psb_private` is the central state object; `struct psb_ops` is the per-platform vtable; `IS_PSB/IS_MRST/IS_CDV` identify families; many register/bit macros and `REG_READ/WRITE*`, `PSB_R/WVDC32`, `PSB_R/WSGX32` wrap MMIO.
- Dependencies/integration/risks: almost every file in this subset depends on it; it is the primary map for understanding ownership and platform split. Study note: many fields are optional or chip-specific, so tracing which `psb_ops` hook populates which field is essential.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_display.c`
- Purpose: generic Intel-style display CRTC support for Poulsbo-class hardware: PLL limits, mode programming, current-mode reconstruction, cursor init, and helper table exports.
- Key symbols/config: `psb_intel_limits[]` plus `psb_intel_clock()` and `psb_intel_limit()` drive PLL search; `psb_intel_crtc_mode_set()` programs DPLL/pipe/plane and special-cases LVDS/SDVO/TV; `psb_intel_crtc_clock_get()` and `psb_intel_crtc_mode_get()` reconstruct current mode from registers; `psb_intel_crtc_init()` allocates `gma_crtc` and sets helper hooks.
- Dependencies/integration/risks: depends on `gma_display` helpers, chip-provided `clock_funcs`, and register maps from `psb_drv.h`; exported as `psb_intel_helper_funcs` and `psb_clock_funcs`. Risk/study note: powered-off mode reconstruction falls back to saved register snapshots, so save/restore correctness directly affects user-visible mode probing.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_drv.h`
- Purpose: shared display-side type/prototype header for GMA500 Intel-style outputs, CRTCs, I2C channels, and connector/encoder wrappers.
- Key symbols/config: defines output type enums (`INTEL_OUTPUT_*`), `psb_intel_mode_device`, `gma_i2c_chan`, `gma_encoder`, `gma_connector`, `psb_intel_crtc_state`, and `gma_crtc`; also declares cross-file helpers such as LVDS, SDVO, GMBUS, DP, and CRTC init routines.
- Dependencies/integration/risks: central ABI for the display-side source files in this subset. Study note: many “generic” helpers are actually platform-sensitive through `dev_priv->ops` and `gma_crtc->clock_funcs`.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_lvds.c`
- Purpose: generic/Poulsbo LVDS support: panel power, backlight (PWM or I2C), mode validation/fixup, connector property handling, save/restore, and LVDS connector init.
- Key symbols/config: `psb_intel_lvds_set_brightness()` dispatches to I2C or PWM based on `dev_priv->lvds_bl->type`; `psb_intel_lvds_mode_fixup()` forces panel-native timings and pipe constraints; `psb_intel_lvds_init()` creates DDC and backlight I2C buses, connector/encoder objects, and discovers fixed modes from EDID/VBT/current hardware state.
- Dependencies/integration/risks: depends on VBT/backlight data, generic I2C helpers, runtime power wrappers, and connector properties from DRM core. Visible risks: property handling uses string comparisons on property names; several paths return `-1` rather than standard errno; init/cleanup is multi-stage and easy to misread.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_modes.c`
- Purpose: tiny EDID/DDC helper for connector probing.
- Key symbols/config: `psb_intel_ddc_get_modes()` wraps `drm_get_edid()`, updates the connector EDID property, and adds modes.
- Dependencies/integration/risks: called by LVDS and likely other output code; straightforward glue with no local policy beyond “EDID if present.”
