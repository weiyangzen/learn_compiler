# Research: sources/bpf-next/drivers/iommu/amd/quirks.c

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/amd/quirks.c`
Purpose: DMI-based IVRS quirk injection for systems with broken IOAPIC device IDs.

Important symbols/configuration:
- `ivrs_ioapic_quirks` table maps specific system models to `(ioapic id, devid)` overrides.
- `ivrs_ioapic_quirk_cb()` calls `add_special_device(IVHD_SPECIAL_IOAPIC, ...)`.
- `amd_iommu_apply_ivrs_quirks()` runs `dmi_check_system(ivrs_quirks)` under `CONFIG_DMI`.

Dependencies:
- DMI core and AMD IVRS helper `add_special_device()`.

Integration role:
- Early platform fixup path for AMD IOMMU discovery tables; affects later device-ID resolution for IOAPIC interrupt remapping.

Risks:
- Highly platform-specific and table-driven; wrong IDs here would misroute interrupt-remap metadata.
- Entire file disappears without `CONFIG_DMI`.

Study notes:
- This is data-heavy, not algorithm-heavy; important if debugging platform-specific interrupt issues.
