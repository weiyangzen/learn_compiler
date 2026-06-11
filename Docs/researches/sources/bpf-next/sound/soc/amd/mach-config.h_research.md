# Research: sources/bpf-next/sound/soc/amd/mach-config.h

Source group: `group-004264-9f94a55703a0`
Grouped report: `Docs/researches/groups/group-004264-9f94a55703a0_research.md`

## `sources/bpf-next/sound/soc/amd/mach-config.h`
Purpose: shared machine-selection header for AMD SoC audio platform code. It exposes machine-table declarations and a compact config record used to choose the correct board/machine description.

Important symbols/configuration:
- Flag bits: `FLAG_AMD_SOF`, `FLAG_AMD_SOF_ONLY_DMIC`, `FLAG_AMD_LEGACY`, `FLAG_AMD_LEGACY_ONLY_DMIC`.
- `ACP_PCI_DEV_ID` is fixed at `0x15E2`.
- External machine tables are declared for multiple AMD families/configurations, including RMB, VanGogh, ACP63, and ACP70 variants, with separate SOF, SDW, and combined SOF+SDW tables.
- `struct config_entry` carries `flags`, `device`, and `dmi_table`.

Dependencies and integration role:
- Depends on `sound/soc-acpi.h` for `struct snd_soc_acpi_mach`.
- This is a glue/header contract layer between PCI probing, DMI-based quirks, and platform machine-driver selection.

Risks:
- The same PCI device ID may map to multiple machine-table choices, so correctness depends on external DMI/config logic not shown here.
- Flags are combinable bit values; ambiguous combinations are possible unless constrained by users elsewhere.

Study notes:
- This header is about policy metadata, not hardware control.
- The core item to track in callers is how `config_entry.flags` and `dmi_table` gate selection among the exported machine arrays.
