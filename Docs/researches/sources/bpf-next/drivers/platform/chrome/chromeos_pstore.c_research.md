# Research: sources/bpf-next/drivers/platform/chrome/chromeos_pstore.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/chromeos_pstore.c`
ChromeOS ramoops instantiator: it chooses a persistent memory range either from an ACPI `GOOG9999` device or from x86 Chromebook DMI heuristics, then registers a `ramoops` platform device with optional ECC size from a module parameter. Integration is with ACPI, DMI, and the pstore/ramoops platform-data ABI. Study note: this file is mostly policy and board detection; runtime logic is delegated entirely to the generic ramoops driver.
