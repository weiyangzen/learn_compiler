# Research: sources/bpf-next/drivers/acpi/processor_core.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/processor_core.c`
- Purpose: translates ACPI processor identifiers into physical CPU IDs and Linux CPU IDs, primarily by parsing `_MAT` first and MADT second; also exposes IOAPIC lookup helpers when `CONFIG_ACPI_HOTPLUG_IOAPIC` is enabled.
- Important symbols: `get_madt_table()` caches MADT mapping; `map_*()` helpers cover x86 LAPIC/x2APIC/LSAPIC plus ARM GICC MPIDR, RISC-V RINTC hartid, and LoongArch CORE_PIC; exported APIs are `acpi_get_phys_id()`, `acpi_get_cpuid()`, `acpi_map_cpuid()`.
- Dependencies: ACPICA table/object APIs (`acpi_get_table`, `acpi_evaluate_object`, `_MAT`), CPU topology helpers (`cpu_physical_id`, `for_each_possible_cpu`), and MADT entry layouts from `acpi/processor.h`.
- Integration role: this is the identifier bridge used by ACPI processor enumeration and hotplug paths to connect namespace objects to kernel CPU numbers.
- Risks: MADT walking advances by `header->length` without an explicit zero-length guard, so malformed firmware could cause a stuck/unsafe walk; `map_mat_entry()` handles several MADT subtypes but omits `ACPI_MADT_TYPE_RINTC`, so `_MAT`-based RISC-V mappings would fall back to MADT only.
- Study notes: the file distinguishes “device declaration” vs legacy processor object matching rules per architecture; `acpi_map_cpuid()` has explicit UP-kernel fallback semantics for firmware that exposes multiple CPU handles without SMP tables.
