# Research: sources/bpf-next/include/acpi/acpi_io.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acpi_io.h`
- Purpose: Linux ACPI I/O mapping shim for physical memory and generic-address accessors.
- Important symbols: fallback inline `acpi_os_ioremap()` using `ioremap_cache()`, global `acpi_permanent_mmap`, mapping helpers `acpi_os_map_iomem`, `acpi_os_unmap_iomem`, `acpi_os_get_iomem`, and generic-address wrappers `acpi_os_map_generic_address` / `unmap`.
- Dependencies/integration: includes Linux `io.h` and arch-specific `asm/acpi.h`; this is OS-side support beneath ACPICA’s physical/GAS access APIs.
- Risks/study notes: mapping lifetime is split across “permanent mmap” policy and explicit unmap helpers; the fallback only applies when an arch does not provide `acpi_os_ioremap`, so platform behavior can diverge.
