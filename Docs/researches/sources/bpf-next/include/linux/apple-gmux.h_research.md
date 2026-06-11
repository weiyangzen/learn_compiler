# Research: sources/bpf-next/include/linux/apple-gmux.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/apple-gmux.h`
- Purpose: detection and basic type classification for Apple `gmux` hardware on dual-GPU Macs.
- Important symbols: ACPI HID `GMUX_ACPI_HID`, port offsets, `enum apple_gmux_type`, probe helpers `apple_gmux_is_indexed()`, `apple_gmux_is_mmio()`, `apple_gmux_detect()`, and cheap presence test `apple_gmux_present()`.
- Dependencies/integration: requires ACPI, PNP, port I/O, and MMIO helpers; guarded by `CONFIG_APPLE_GMUX`.
- Risks/study notes: detection intentionally probes hardware and can distinguish false-positive ACPI enumeration from real presence; the fallback stub signature for `apple_gmux_detect()` uses `bool *indexed_ret`, which differs from the enabled form’s `enum apple_gmux_type *`, so consumers must compile only through the header interface, not hand-declare.
