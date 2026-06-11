## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_encoders.c`
- Purpose: ATOMBIOS-backed display encoder control for legacy AMDGPU display paths. It bridges DRM encoder/connector objects to BIOS command tables for backlight, DAC/DVO/DIG programming, DP/eDP sequencing, connector detection, and BIOS scratch register synchronization.
- Important symbols/configuration: `amdgpu_atombios_encoder_get/set_backlight_level*` read/write `mmBIOS_SCRATCH_2`; `amdgpu_atombios_encoder_init_backlight` registers a Linux backlight device when `ATOM_BIOS_INFO_BL_CONTROLLED_BY_GPU` and native ACPI backlight policy allow it; `amdgpu_atombios_encoder_mode_fixup` applies timing fixes and invokes DP link config; `amdgpu_atombios_encoder_get_encoder_mode` maps DRM connector state to ATOM modes (`CRT`, `DVI`, `HDMI`, `LVDS`, `DP`, `TV`); `amdgpu_atombios_encoder_setup_dig_encoder`, `_setup_dig_transmitter`, `_setup_dvo`, `_setup_dac`, and `_setup_external_encoder` marshal multiple ATOM table versions via versioned unions.
- Dependencies: relies on ATOM command/data tables (`GetIndexIntoMasterTable`, `amdgpu_atom_parse_cmd_header`, `amdgpu_atom_execute_table`), DRM connector/encoder state, DP helpers from `atombios_dp.h`, backlight and ACPI video subsystems, and register macros from ASIC headers such as `bif_4_1_d.h`.
- Integration role: central control layer for legacy DCE encoder bring-up and teardown. `amdgpu_atombios_encoder_dpms` dispatches by encoder type; `amdgpu_atombios_encoder_set_crtc_source` binds a CRTC to the selected encoder block; `amdgpu_atombios_encoder_init_dig` initializes transmitters once during startup; LCD info parsing seeds panel native mode and optional BIOS-supplied fake EDID.
- Risks: heavy dependence on ATOM table revision matching makes version handling fragile; many branches silently no-op on missing `enc_priv`, absent connector, or unsupported encoder IDs; scratch-register-based detection/backlight state can desynchronize from hardware/firmware expectations; `amdgpu_atombios_encoder_fini_backlight` allocates `amdgpu_backlight_privdata` but frees via `amdgpu_legacy_backlight_privdata *`, which is worth checking in surrounding type definitions.
- Study notes: read in three passes: backlight path, mode/encoder-mode selection path, then DIG transmitter/encoder setup path. The unions encode ABI compatibility with multiple BIOS table layouts; understanding `frev/crev` branching is key. The LVDS parser also demonstrates how ATOM data tables embed relative/absolute patch-record sub-tables.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_encoders.h`
- Purpose: public prototypes for the ATOMBIOS encoder helper layer implemented in `atombios_encoders.c`.
- Important symbols/configuration: exposes backlight helpers, mode fixup, DIG transmitter/encoder setup, DPMS, CRTC source selection, DAC/DIG detect, BIOS scratch updates, and LVDS/DIG private-info constructors.
- Dependencies: depends on core AMDGPU types such as `struct amdgpu_device`, `struct amdgpu_encoder`, and DRM encoder/connector types from included headers elsewhere.
- Integration role: lets display pipeline code call encoder helpers without exposing the versioned table-marshalling internals.
- Risks: header is prototype-only, so correctness depends on external struct definitions staying aligned with implementation assumptions.
- Study notes: use this file as the API map for the much larger `.c` implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_i2c.c`
- Purpose: ATOMBIOS-driven hardware I2C transport for display-side devices such as DDC/EDID paths and simple sideband transactions.
- Important symbols/configuration: `TARGET_HW_I2C_CLOCK` is fixed at 50; `ATOM_MAX_HW_I2C_WRITE` and `ATOM_MAX_HW_I2C_READ` reflect BIOS command limits, not hardware limits; `amdgpu_atombios_i2c_process_i2c_ch` packages `PROCESS_I2C_CHANNEL_TRANSACTION_PS_ALLOCATION` and serializes access with `chan->mutex`; `amdgpu_atombios_i2c_xfer` adapts Linux `i2c_msg` arrays into chunked BIOS transactions.
- Dependencies: uses the ATOM `ProcessI2cChannelTransaction` command table, `adev->mode_info.atom_context->scratch` for returned data, Linux I2C core types, and `amdgpu_atombios_copy_swap` for readback byte handling.
- Integration role: provides the adapter callbacks for AMDGPU’s I2C channels and a direct one-shot helper `amdgpu_atombios_i2c_channel_trans`.
- Risks: write transactions larger than 3 bytes are rejected and chunking logic may not match devices that expect register index plus multi-byte payload atomically; `amdgpu_atombios_i2c_channel_trans` does not clear or inspect status like the main path; fixed 50 kHz may matter for marginal devices.
- Study notes: the BIOS command ABI is unusually constrained. Read `amdgpu_atombios_i2c_xfer` together with Linux I2C semantics to understand why probe, read, and write cases diverge.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_i2c.h`
- Purpose: declarations for the ATOMBIOS I2C adapter functions.
- Important symbols/configuration: exports `amdgpu_atombios_i2c_xfer`, `amdgpu_atombios_i2c_func`, and `amdgpu_atombios_i2c_channel_trans`.
- Dependencies: tied to Linux `i2c_adapter`/`i2c_msg` and `struct amdgpu_device`.
- Integration role: used when wiring AMDGPU I2C buses into the kernel I2C framework.
- Risks: none in the header itself beyond the narrow helper API surface.
- Study notes: minimal header; the `.c` file contains all substantive behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik.c`
- Purpose: top-level Common Islands (CIK) ASIC support for early init, reset, register accessors, clock/programming helpers, PCIe policy, allowed debug register reads, codec capability reporting, and IP-block composition.
- Important symbols/configuration: `cik_query_video_codecs` advertises encode/decode capabilities by ASIC; indirect register accessors `cik_pcie_rreg/wreg`, `cik_smc_rreg/wreg`, `cik_uvd_ctx_rreg/wreg`, `cik_didt_rreg/wreg` install backend hooks into `adev->reg.*`; large `*_golden_*` arrays hold mask/value register programming sequences consumed by `cik_init_golden_registers`; `cik_asic_funcs` publishes the ASIC vtable; `cik_set_ip_blocks` assembles the per-chip IP block stack and chooses DCE/DC/VKMS display implementations.
- Dependencies: broad cross-subsystem coupling to GMC, GFX, IH, SDMA, DCE/DC display, UVD/VCE video, SMU/DPM, PCIe helpers, AtomBIOS clock divider helpers, and kernel PCI APIs.
- Integration role: this is the architectural glue for CIK devices. `cik_common_early_init` sets function pointers and capability flags; `cik_common_hw_init` applies common hardware programming; reset and BIOS-read helpers are called during device bring-up, recovery, and diagnostics.
- Risks: many behaviors are chip- and revision-specific, with hardcoded tables and device IDs; reset selection falls back between BACO and PCI config reset, so misdetected support could strand hardware; `cik_read_register` intentionally restricts readable registers, meaning tooling must stay within this whitelist; PCIe Gen2/Gen3 and ASPM programming directly manipulate link state and can be platform-sensitive.
- Study notes: break the file into domains: accessor hooks, golden-register programming, reset/recovery, clock helpers, PCIe policy, and IP-block assembly. The most integration-critical outputs are `adev->asic_funcs`, `adev->cg_flags/pg_flags`, and the ordered calls in `cik_set_ip_blocks`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik.h`
- Purpose: small public interface for CIK-wide helpers.
- Important symbols/configuration: `CIK_FLUSH_GPU_TLB_NUM_WREG` is consumed by ring frame-size calculations; exports `cik_srbm_select`, `cik_set_ip_blocks`, and `legacy_doorbell_index_init`.
- Dependencies: uses `struct amdgpu_device`.
- Integration role: shared declarations for other CIK source files, especially SDMA and common setup.
- Risks: the constant is ABI-relevant for ring packet budgeting; mismatches with emit code would cause ring overflow/accounting bugs.
- Study notes: treat this as the cross-file glue header, not a full hardware-definition header.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_ih.c`
- Purpose: interrupt handler (IH) IP block implementation for CIK, including ring-buffer setup, enable/disable paths, vector decoding, idle/reset handling, and IP registration.
- Important symbols/configuration: `cik_ih_irq_init` allocates/configures the hardware ring via `mmIH_*` registers and sets writeback addresses; `cik_ih_get_wptr` handles overflow recovery by advancing `rptr` to `(wptr + 16)` and toggling `WPTR_OVERFLOW_CLEAR`; `cik_ih_decode_iv` decodes 128-bit legacy IV entries into `amdgpu_iv_entry`; `cik_ih_funcs` plugs into the generic IRQ framework.
- Dependencies: depends on generic AMDGPU IH/IRQ domain helpers, PCI bus mastering, and register definitions from BIF/OSS headers.
- Integration role: supplies the CIK `AMD_IP_BLOCK_TYPE_IH` block and the per-device `adev->irq.ih_funcs` implementation used by the common IRQ processing path.
- Risks: overflow handling intentionally skips overwritten vectors, so events can be lost under interrupt storms; decode logic hardcodes legacy client format and only extracts a subset of fields; hardware enablement differs depending on MSI availability because `IH_CNTL__RPTR_REARM_MASK` is conditional.
- Study notes: the critical state machine is init -> enable -> fetch/decode -> set_rptr. Follow `adev->irq.ih` fields (`ring`, `rptr`, `wptr_cpu`, `wptr_addr`) to understand data flow.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_ih.h`
- Purpose: header exposing the CIK IH IP block descriptor.
- Important symbols/configuration: `extern const struct amdgpu_ip_block_version cik_ih_ip_block;`.
- Dependencies: consumed by common ASIC assembly code in `cik.c`.
- Integration role: lets `cik_set_ip_blocks` register the IH block.
- Risks: none in the header itself.
- Study notes: pair with `cik_ih.c` to see how AMDGPU’s IP block framework externalizes subsystems.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_sdma.c`
- Purpose: CIK System DMA engine implementation covering firmware loading, ring setup, IB submission, fences, VM PTE updates, buffer copy/fill helpers, IRQ processing, clock-gating hooks, and IP block lifecycle.
- Important symbols/configuration: `sdma_offsets[]` maps instance 0/1 register windows; `MODULE_FIRMWARE(...)` declares required microcode blobs; `cik_sdma_init_microcode` selects filenames by `asic_type`; `cik_sdma_ring_funcs` defines packet emission sizes and entry points; `cik_sdma_vm_pte_funcs` provides VM update emitters; `cik_sdma_trap_irq_funcs` and `cik_sdma_illegal_inst_irq_funcs` bind IRQ handling; `cik_ctx_switch_enable` optionally programs `amdgpu_sdma_phase_quantum`.
- Dependencies: relies on firmware headers, AMDGPU ring/IB/fence/VM infrastructure, SRBM selection from `cik.c`, packet/register macros from `cikd.h` and generated register headers, and IRQ infrastructure.
- Integration role: this is the DMA execution backend for buffer moves, VM updates, and one or two user-visible SDMA rings. It also becomes `adev->mman.buffer_funcs` and the VM PTE scheduler backend.
- Risks: compute/RLC queue support is stubbed (`cik_sdma_rlc_stop/resume` are TODO), so only gfx-ring functionality is present here; firmware absence is fatal; ring/IB packet alignment rules are strict (`8 DW` boundaries, explicit NOP padding); illegal instruction IRQ escalates to `drm_sched_fault`, so malformed command streams will fault the scheduler.
- Study notes: useful reading order is firmware load/startup, ring emit primitives, test paths, VM emitters, then IRQ. The `emit_frame_size` calculation in `cik_sdma_ring_funcs` is an important contract with generic ring allocation logic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_sdma.h`
- Purpose: header exposing the CIK SDMA IP block descriptor.
- Important symbols/configuration: `extern const struct amdgpu_ip_block_version cik_sdma_ip_block;`.
- Dependencies: used by `cik_set_ip_blocks`.
- Integration role: registration hook for the CIK DMA subsystem.
- Risks: none in the header itself.
- Study notes: the substantive API is embedded in `cik_sdma.c` via function tables rather than separate prototypes.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cikd.h`
- Purpose: hardware-definition header for CIK, mixing register offsets, bitfield macros, PM4 packet encodings, SDMA packet encodings, display-format constants, and raster/tile configuration helpers.
- Important symbols/configuration: defines display register block offsets (`CRTC*`, `HPD*`, `AUD*`), PM4 packet constructors (`PACKET0`, `PACKET3`, opcode constants), SDMA packet constructor/opcodes (`SDMA_PACKET`, `SDMA_OPCODE_*`), `SDMA_MAX_INSTANCE`, and many display/tile-format enumerations used across CIK display/GFX/DMA code.
- Dependencies: consumed widely by CIK GFX/SDMA/display code; assumes other `REG_SET_FIELD`-style helpers and generated register headers exist.
- Integration role: acts as the shared symbolic ABI for command stream generation and low-level hardware programming.
- Risks: this file is effectively protocol definition. Any mismatch between these macros and hardware packet formats would corrupt command streams. It also mixes multiple domains in one header, so accidental cross-domain inclusion is easy.
- Study notes: treat PM4 and SDMA portions as command ABI references. The packet macros are especially important when reading ring emit code in `cik_sdma.c` and other CIK GFX files.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_ci.h`
- Purpose: static clear-state/default-register tables for CI-class context state, represented as register extents grouped by section.
- Important symbols/configuration: `ci_SECT_CONTEXT_def_1` through `_7` contain default values and holes for contiguous register spans; `ci_SECT_CONTEXT_defs` maps each array to a base register index and count; `ci_cs_data` tags the whole set as `SECT_CONTEXT`.
- Dependencies: relies on `struct cs_extent_def` and `struct cs_section_def` from `clearstate_defs.h`; consumed by code that uploads or validates clear-state/context defaults.
- Integration role: data-only ABI artifact describing the initial graphics context image for CI hardware.
- Risks: because this is dense positional data, off-by-one edits or register-map drift are hard to review and can silently corrupt GPU context programming. “HOLE” placeholders matter for indexing continuity.
- Study notes: do not read as executable logic. Instead, view it as a serialized register-default table keyed by base register plus extent length.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_defs.h`
- Purpose: small schema header for clear-state table descriptions.
- Important symbols/configuration: `enum section_id` defines section kinds (`SECT_CONTEXT`, `SECT_CLEAR`, `SECT_CTRLCONST`); `struct cs_extent_def` stores extent pointer, base register index, and count; `struct cs_section_def` binds a section array to its section ID.
- Dependencies: intended for inclusion by hardware-specific clear-state tables such as `clearstate_ci.h`.
- Integration role: provides the common metadata format for generated/static clear-state datasets.
- Risks: this is structural glue; errors here would affect all clear-state table consumers, but the definitions are straightforward.
- Study notes: use this as the schema when interpreting `clearstate_ci.h` and similar generated headers.
