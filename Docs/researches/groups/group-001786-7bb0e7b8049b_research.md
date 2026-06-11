## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_acpi.h`
Purpose: header-only ABI map for Radeon ACPI interactions. It documents and names the firmware control methods the driver uses: `ATIF` for BIOS/notification exchange, `ATPX` for hybrid graphics and dGPU power/mux control, `ATRM` for VBIOS ROM reads on PowerXpress, and `ATCS` for chipset-specific PCIe/dock functionality.

Important symbols/configuration: the file is mostly numeric protocol constants such as `ATIF_FUNCTION_*`, `ATPX_FUNCTION_*`, `ATCS_FUNCTION_*`, plus bitmasks for supported notifications/functions, pending BIOS requests, display vectors, power-source values, PCIe request types, and return codes. The only callable API here is a small `CONFIG_VGA_SWITCHEROO`-guarded ATPX helper surface: `radeon_register_atpx_handler()`, `radeon_has_atpx()`, `radeon_is_atpx_hybrid()`, and related power-display queries.

Dependencies: only forward declarations for `struct radeon_device` and `struct acpi_bus_event`; real behavior lives elsewhere. The compile-time dependency on `CONFIG_VGA_SWITCHEROO` makes ATPX integration optional.

Integration role: shared contract between ACPI-handling code and the rest of the Radeon driver. The comments are effectively part of the binary interface because they define argument and output buffer layouts byte-for-byte.

Risks: there are no C structs for the ACPI payloads, so callers must manually marshal fixed-size buffers exactly as documented. Any mismatch in field order, width, or bit interpretation will silently break firmware interaction. Because this is just constants, correctness depends entirely on consumers respecting the documented layouts.

Study notes: treat the long comments as the primary spec. The naming is consistent: `*_SUPPORTED` describes capability bits, `ATIF_*_REQUEST` describes pending BIOS requests, and display/power enums are shared vocabulary for downstream ACPI code.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_agp.c`
Purpose: AGP transport setup and lifecycle for Radeon devices when `CONFIG_AGP` is enabled. It initializes AGP bridge state, queries capabilities, applies hardware-specific speed quirks, enables the selected AGP mode, and wires AGP aperture values into the device memory controller/GTT fields.

Important symbols/configuration: `struct radeon_agpmode_quirk` and `radeon_agpmode_quirk_list[]` encode exact host bridge + GPU + subsystem matches that force safer AGP rates. The helper chain is `radeon_agp_head_init()` -> `radeon_agp_head_acquire()` -> `radeon_agp_head_info()` -> `radeon_agp_head_enable()`. The main policy function is `radeon_agp_init()`, which computes `default_mode` from `RADEON_AGP_STATUS`/`RADEON_AGPv3_MODE`, validates the module/global override `radeon_agpmode`, disables fast writes via `mode.mode &= ~RADEON_AGP_FW_MODE`, and then programs `rdev->mc.agp_base`, `gtt_size`, `gtt_start`, and `gtt_end`. Resume/suspend are thin wrappers around init/fini.

Dependencies: Linux PCI and AGP backend helpers (`agp_find_bridge`, `agp_backend_acquire`, `agp_enable`, `agp_copy_info`), DRM core types, and Radeon-local register macros/types from `radeon.h` such as `RREG32`, `WREG32`, family IDs, and AGP mode bit definitions.

Integration role: this is the transport-specific path for older AGP hardware. Its output feeds the generic memory-management side by establishing the GTT aperture and by leaving `rdev->agp` in an acquired/enabled state for later use.

Risks: `radeon_agpmode` is mutated in place, so validation/defaulting has global side effects beyond the current call. Quirk matching is strict and table-driven; unsupported bad combinations fall back to generic logic and may remain unstable. For families above `CHIP_RV350`, the code trusts host-provided mode bits because those chips may not expose `RADEON_AGP_STATUS`, so misconfigured platform firmware cannot be cross-checked here. AGP is hard-disabled for apertures under 32 MiB.

Study notes: the distinction between AGP transport and the GART implementation matters. This file only negotiates/activates AGP and populates aperture-derived MC fields; fallback away from AGP is handled elsewhere, notably by `radeon_agp_disable()` in `radeon_asic.c`.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_asic.c`
Purpose: central Radeon ASIC dispatch table definition and family selection. It builds per-family `struct radeon_asic` instances and ring descriptors, initializes register accessor callbacks, handles AGP-to-PCI/PCIe fallback, and chooses the correct callback matrix in `radeon_asic_init()` based on `rdev->family` and flags.

Important symbols/configuration: `radeon_invalid_rreg()`/`radeon_invalid_wreg()` are fail-fast placeholders for unsupported register apertures; `radeon_register_accessor_init()` installs default accessors and then overrides them based on family (`pll`, `mc`, `pciep`, plus `pcie_reg_mask`). `radeon_agp_disable()` rewrites transport flags and swaps GART callback implementations depending on family. The bulk of the file is static `struct radeon_asic_ring` and `struct radeon_asic` objects such as `r100_asic`, `r600_asic`, `evergreen_asic`, `si_asic`, `ci_asic`, and `kv_asic`; each packages init/fini, reset, ring ops, IRQ, display, copy, HPD, PM, DPM, VM, and page-flip hooks. `radeon_asic_init()` also sets `num_crtc`, `has_uvd`, `has_vce`, `cg_flags`, and `pg_flags`, and applies module-parameter gates via `radeon_uvd`/`radeon_vce`.

Dependencies: broad internal driver surface from `atom.h`, `radeon.h`, `radeon_asic.h`, and `radeon_reg.h`, plus kernel PCI/console/VGA headers. Nearly every function pointer here is implemented elsewhere and declared in `radeon_asic.h`.

Integration role: this is the driver’s per-chip polymorphism layer. Higher-level code can call through `rdev->asic` without repeated family checks, while this file concentrates the mapping from GPU family to operational behavior and hardware feature availability.

Risks: several shared static `struct radeon_asic` objects are mutated at runtime. Visible examples are the `CHIP_R420` fallback path that rewrites PM/backlight callbacks when `rdev->bios == NULL`, and the final `RADEON_IS_IGP` block that nulls memory-clock callbacks through `rdev->asic`. Because these structs are global per-family singletons, per-device mutation can leak across devices and is a concurrency/reentrancy hazard. More generally, many function-pointer slots are intentionally `NULL`, so callers must tolerate absent capabilities. Family feature gating is heavily table-driven; mistakes in `num_crtc`, `has_uvd/has_vce`, or `cg_flags/pg_flags` directly change runtime capability exposure.

Study notes: read this file as a matrix, not an algorithm. The important pattern is reuse: ring descriptors are shared across families, then assembled into larger `radeon_asic` tables. `radeon_asic_init()` is the authoritative place to study family taxonomy, transport distinctions (`AGP`/`PCIe`/`PCI`), multimedia presence, and power-management feature flags.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_asic.h`
Purpose: declaration hub for family-specific Radeon implementation entry points. It exposes the callable surface that `radeon_asic.c` plugs into `struct radeon_asic` tables and groups prototypes by hardware generation.

Important symbols/configuration: it defines a few small save-state structs used around MC/VGA transitions (`struct r100_mc_save`, `struct rv515_mc_save`, `struct evergreen_mc_save`) and then declares a very large set of generation-scoped functions: init/fini, suspend/resume, IRQ, register accessors, ring helpers, GART helpers, copy engines, HPD, PM/DPM hooks, VM operations, UVD/VCE helpers, and clock/temperature queries. Naming is regular: `r600_*`, `evergreen_*`, `si_*`, `cik_*`, etc., which mirrors the dispatch tables in `radeon_asic.c`.

Dependencies: this header assumes many Radeon/DRM/kernel types are already available (`struct radeon_device`, `struct radeon_ring`, `struct drm_encoder`, `struct seq_file`, `enum radeon_hpd_id`, and more). It therefore functions as an internal header in a controlled include environment rather than a standalone public API.

Integration role: it is the interface boundary between the ASIC-selection layer and the actual per-generation implementations. Without this header, `radeon_asic.c` could not type-check the callback assignments that define driver behavior.

Risks: the file is manually maintained and very large, so prototype drift is an obvious maintenance hazard. Because it relies on prior type visibility instead of including all required declarations itself, include-order mistakes can break builds or hide dependency edges. The breadth of the prototype surface also makes it easy for new family support to miss one required hook.

Study notes: use it as a map of subsystem coverage by generation. The fastest way to navigate the Radeon driver is to pair a family block here with the corresponding `struct radeon_asic` instance in `radeon_asic.c` and then follow the specific function names into their implementation files.
