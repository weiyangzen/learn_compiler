# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_bios.c

Source group: `group-001787-84cabc946fc7`
Grouped report: `Docs/researches/groups/group-001787-84cabc946fc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_bios.c`
- Purpose: BIOS acquisition layer; tries multiple firmware sources and several “disabled ROM” hardware bring-up sequences to populate `rdev->bios` and detect ATOM vs COMBIOS.
- Important symbols/config: fetch paths `radeon_atrm_get_bios()`, `radeon_acpi_vfct_bios()`, `igp_read_bios_from_vram()`, `radeon_read_bios()`, `radeon_read_platform_bios()`, family-specific disabled-ROM readers (`ni_*`, `r700_*`, `r600_*`, `avivo_*`, `legacy_*`), and top-level `radeon_get_bios()`.
- Dependencies/integration: depends on PCI ROM mapping, ACPI ATRM/VFCT tables, I/O memory mapping, and direct register programming to temporarily re-enable ROM access on posted/disabled devices.
- Risks/study notes: this is hardware-fragile code with many save/restore register sequences; failures here can masquerade as later ATOM parsing problems. Final validation is minimal but important: x86 ROM signature, data-structure offsets, and `"ATOM"/"MOTA"` detection drive the rest of initialization.
