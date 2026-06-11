## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_psr.c`
- Purpose: implements i915 Panel Self Refresh end to end, covering PSR1, PSR2 selective update, and Panel Replay; it handles sink capability discovery, atomic-state validation, source/sink enable/disable, runtime exits/re-entry, IRQ/error handling, frontbuffer integration, and debugfs status.
- Important symbols/config: `intel_psr_compute_config()` and `intel_psr_compute_config_late()` decide `has_psr`/`has_panel_replay`/`has_sel_update`; `intel_psr_enable_locked()` / `intel_psr_disable_locked()` program runtime state in `intel_dp->psr`; `intel_psr_invalidate()` / `intel_psr_flush()` bridge software frontbuffer tracking; `intel_psr2_sel_fetch_update()` computes selective-fetch regions and manual tracking control; many branches are keyed by `DISPLAY_VER()`, VBT timings, DPCD capability bytes, debug flags, ALPM capability, DSC/VRR state, and hardware workarounds.
- Dependencies and integration: tightly coupled with DP AUX/DPCD helpers, atomic modeset state, ALPM, DMC/DC state handling, frontbuffer tracking, VRR/DSC helpers, quirk checks, workqueues, and register definitions from `intel_psr_regs.h`; it is called during connector init, atomic check/commit, plane update sequencing, HPD short-pulse handling, vblank/DC notifications, and debugfs reads.
- Risks and study notes: this file is branch-heavy and race-prone because PSR state spans hardware state machines, delayed work, frontbuffer callbacks, and mutex-protected runtime state; selective-update geometry and version-specific register semantics are easy regression points; there is an explicit TODO for falling back from Panel Replay in late validation; study the lifecycle in order: DPCD init -> config computation -> sink/source enable -> invalidate/flush -> IRQ/short-pulse recovery -> debugfs inspection.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_psr.h`
- Purpose: public interface for the PSR subsystem and the `CAN_PANEL_REPLAY()` capability macro.
- Important symbols/config: exports init (`intel_psr_init`, `intel_psr_init_dpcd`), config (`intel_psr_compute_config`, `_late`, guardband/latency helpers), runtime control (`pause`, `resume`, `disable`, `invalidate`, `flush`, idle waits), selective-fetch helpers, notifications for DC/vblank/pipe changes, and debugfs entry points.
- Dependencies and integration: included by other display components that need to query PSR capability, participate in atomic sequencing, or notify PSR about rendering/power/display events.
- Risks and study notes: the API surface is broad and stateful; most functions assume callers already have the correct atomic/locking context, so this header is best read alongside `intel_psr.c` call sites.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_psr_regs.h`
- Purpose: register and bitfield map for PSR/PSR2/Panel Replay/ALPM MMIO programming across multiple display generations.
- Important symbols/config: `EDP_PSR_CTL`, `EDP_PSR2_CTL`, `EDP_PSR_STATUS`, `EDP_PSR2_STATUS`, `PSR2_MAN_TRK_CTL`, `PSR_EVENT`, `TRANS_PSR_IMR/IIR`, `TRANS_EXITLINE`, `ALPM_CTL*`, `PR_ALPM_CTL`, and Lunar Lake specific `LNL_SFF_CTL`/`LNL_CFF_CTL`.
- Dependencies and integration: consumed primarily by `intel_psr.c` and ALPM-related code to compose version-specific register writes with `REG_FIELD_PREP` helpers.
- Risks and study notes: several fields change meaning by generation or platform, for example shared bit positions in `EDP_PSR2_CTL` and fixed-versus-transcoder-relative register layout; study by grouping into control, status, IRQ, manual tracking, and ALPM blocks rather than reading top to bottom.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_qp_tables.c`
- Purpose: stores static DSC rate-control QP lookup tables and exposes helpers to fetch min/max QP by bits-per-component, buffer range, bits-per-pixel index, and 4:2:0 vs 4:4:4 mode.
- Important symbols/config: the `rc_range_*` arrays encode C-model-derived tables; `PARAM_TABLE` dispatches by `bpc`; `intel_lookup_range_min_qp()` and `intel_lookup_range_max_qp()` are the only exported logic.
- Dependencies and integration: depends on `drm_dsc.h` for `DSC_NUM_BUF_RANGES`; it is a data backend for DSC PPS/rate-control configuration elsewhere in i915.
- Risks and study notes: there is no bounds checking on `buf_i` or `bpp_i`; the caller must convert bpp to the correct 0.5-step index and honor the comment that YCbCr420 PPS bpp encoding differs from target bpp; unsupported `bpc` falls through `MISSING_CASE()` and returns `0`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_qp_tables.h`
- Purpose: declares the two DSC QP lookup helpers.
- Important symbols/config: `intel_lookup_range_min_qp()` and `intel_lookup_range_max_qp()` take `bpc`, buffer index, bpp index, and `is_420`.
- Dependencies and integration: lightweight interface used by display compression code without exposing the large table data.
- Risks and study notes: the contract is implicit; valid index ranges live in the `.c` file and in DSC spec/model assumptions, not in this header.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_quirks.c`
- Purpose: centralizes PCI-, DMI-, and DPCD-identified quirks for display hardware and panel/sink behavior.
- Important symbols/config: quirk hooks set bitmasks via `intel_set_quirk()` or `intel_set_dpcd_quirk()`; exported initializers are `intel_init_quirks()` and `intel_init_dpcd_quirks()`; notable actions include disabling LVDS SSC, inverting brightness, forcing backlight presence, increasing timing delays, limiting eDP rate, applying fast-wake sync quirks, and disabling eDP Panel Replay.
- Dependencies and integration: relies on PCI IDs, DMI matching, `drm_dp_dpcd_ident`, and logs via DRM; the resulting quirk bits are consumed across the display stack, including PSR logic checking `QUIRK_DISABLE_EDP_PANEL_REPLAY`.
- Risks and study notes: matching is table-driven and can deliberately wildcard device IDs or sink device IDs, so maintenance errors can over-apply quirks; hooks only set flags and log, so behavior changes are indirect and must be traced to consumers.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_quirks.h`
- Purpose: defines the quirk ID enum and the query/init API.
- Important symbols/config: `enum intel_quirk_id` includes both platform-level and DPCD/sink-level quirks, notably `QUIRK_FW_SYNC_LEN` and `QUIRK_DISABLE_EDP_PANEL_REPLAY`.
- Dependencies and integration: included wherever code needs to initialize quirk state or gate behavior on a known quirk bit.
- Risks and study notes: this is a shared contract file; adding enum members changes bit positions used in masks, so it must stay synchronized with all producers and consumers.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_rom.c`
- Purpose: provides a small abstraction for reading Intel display ROM data either from mapped PCI option ROM or from SPI via MMIO-triggered uncore reads.
- Important symbols/config: internal `struct intel_rom` holds backend-specific state and function pointers; constructors are `intel_rom_spi()` and `intel_rom_pci()`; shared accessors are `intel_rom_read32/16()`, `intel_rom_read_block()`, `intel_rom_find()`, `intel_rom_size()`, and `intel_rom_free()`.
- Dependencies and integration: SPI mode uses `intel_uncore` plus `intel_oprom_regs.h`; PCI mode uses `pci_map_rom()` / `pci_unmap_rom()`; this is a reusable binary-access layer for option-ROM parsing code elsewhere.
- Risks and study notes: the generic `intel_rom_read_block()` fallback copies in 32-bit increments and assumes size compatibility with that path; SPI mode hardcodes `rom->size = 0x200000` in this file; only the PCI backend installs a custom `free` or block reader.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_rom.h`
- Purpose: public API for the ROM reader abstraction.
- Important symbols/config: exposes SPI and PCI constructors plus read/find/size/free helpers over opaque `struct intel_rom`.
- Dependencies and integration: used by code that needs raw option ROM access without knowing the transport.
- Risks and study notes: ownership is explicit through `intel_rom_free()`; the header does not describe backend limitations, so callers need the `.c` behavior for assumptions like ROM size and block-read semantics.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sbi.c`
- Purpose: serializes and executes IOSF Sideband Interface transactions for display-side registers behind the SBI transport.
- Important symbols/config: `intel_sbi_rw()` is the core engine; it polls `SBI_CTL_STAT` for ready/busy, writes address/data, chooses command encoding from `enum intel_sbi_destination`, and reports timeout/failure; public helpers are `intel_sbi_read()`, `intel_sbi_write()`, lock/unlock, and init/fini.
- Dependencies and integration: depends on firmware-safe display register accessors from `intel_de.h` and bit definitions from `intel_sbi_regs.h`; callers are expected to hold `display->sbi.lock`, and the function asserts that.
- Risks and study notes: `intel_sbi_read()`/`write()` do not propagate transaction errors to callers, so failed reads silently return `0`; command selection mixes destination-specific opcodes with an extra write bit rather than using dedicated write op constants, which is worth checking when auditing SBI users.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sbi.h`
- Purpose: declares the SBI access API and the destination enum.
- Important symbols/config: `enum intel_sbi_destination` distinguishes `SBI_ICLK` and `SBI_MPHY`; exported helpers cover lifecycle, explicit lock management, and raw 16-bit-register reads/writes.
- Dependencies and integration: included by display code needing serialized SBI access to clock/PHY-side registers.
- Risks and study notes: callers must understand that lock management is manual and that the public read/write wrappers are not error-reporting interfaces.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sbi_regs.h`
- Purpose: defines SBI transport registers plus a set of SBI target offsets/bitfields used for SSC and buffer-control programming.
- Important symbols/config: `SBI_ADDR`, `SBI_DATA`, `SBI_CTL_STAT`, ready/busy/response fields, destination and opcode encodings, plus target offsets such as `SBI_SSCDIVINTPHASE6`, `SBI_SSCCTL6`, `SBI_SSCAUXDIV6`, `SBI_DBUFF0`, and `SBI_GEN0`.
- Dependencies and integration: used directly by `intel_sbi.c` for transport and by higher-level SBI consumers for register-specific payload formatting.
- Risks and study notes: this file mixes transport-layer and target-register definitions; some macros use older shift/mask style rather than `REG_FIELD_PREP`, so callers must avoid double-shifting or mixing styles incorrectly.
