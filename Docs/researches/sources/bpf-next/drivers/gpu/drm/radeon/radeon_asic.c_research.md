# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_asic.c

Source group: `group-001786-7bb0e7b8049b`
Grouped report: `Docs/researches/groups/group-001786-7bb0e7b8049b_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_asic.c`
Purpose: central Radeon ASIC dispatch table definition and family selection. It builds per-family `struct radeon_asic` instances and ring descriptors, initializes register accessor callbacks, handles AGP-to-PCI/PCIe fallback, and chooses the correct callback matrix in `radeon_asic_init()` based on `rdev->family` and flags.

Important symbols/configuration: `radeon_invalid_rreg()`/`radeon_invalid_wreg()` are fail-fast placeholders for unsupported register apertures; `radeon_register_accessor_init()` installs default accessors and then overrides them based on family (`pll`, `mc`, `pciep`, plus `pcie_reg_mask`). `radeon_agp_disable()` rewrites transport flags and swaps GART callback implementations depending on family. The bulk of the file is static `struct radeon_asic_ring` and `struct radeon_asic` objects such as `r100_asic`, `r600_asic`, `evergreen_asic`, `si_asic`, `ci_asic`, and `kv_asic`; each packages init/fini, reset, ring ops, IRQ, display, copy, HPD, PM, DPM, VM, and page-flip hooks. `radeon_asic_init()` also sets `num_crtc`, `has_uvd`, `has_vce`, `cg_flags`, and `pg_flags`, and applies module-parameter gates via `radeon_uvd`/`radeon_vce`.

Dependencies: broad internal driver surface from `atom.h`, `radeon.h`, `radeon_asic.h`, and `radeon_reg.h`, plus kernel PCI/console/VGA headers. Nearly every function pointer here is implemented elsewhere and declared in `radeon_asic.h`.

Integration role: this is the driver’s per-chip polymorphism layer. Higher-level code can call through `rdev->asic` without repeated family checks, while this file concentrates the mapping from GPU family to operational behavior and hardware feature availability.

Risks: several shared static `struct radeon_asic` objects are mutated at runtime. Visible examples are the `CHIP_R420` fallback path that rewrites PM/backlight callbacks when `rdev->bios == NULL`, and the final `RADEON_IS_IGP` block that nulls memory-clock callbacks through `rdev->asic`. Because these structs are global per-family singletons, per-device mutation can leak across devices and is a concurrency/reentrancy hazard. More generally, many function-pointer slots are intentionally `NULL`, so callers must tolerate absent capabilities. Family feature gating is heavily table-driven; mistakes in `num_crtc`, `has_uvd/has_vce`, or `cg_flags/pg_flags` directly change runtime capability exposure.

Study notes: read this file as a matrix, not an algorithm. The important pattern is reuse: ring descriptors are shared across families, then assembled into larger `radeon_asic` tables. `radeon_asic_init()` is the authoritative place to study family taxonomy, transport distinctions (`AGP`/`PCIe`/`PCI`), multimedia presence, and power-management feature flags.
