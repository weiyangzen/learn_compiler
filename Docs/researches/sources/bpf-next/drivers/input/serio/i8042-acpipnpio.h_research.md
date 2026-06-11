# Research: sources/bpf-next/drivers/input/serio/i8042-acpipnpio.h

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/i8042-acpipnpio.h`
Purpose: x86/LoongArch/ia64 platform backend for `i8042.c`, covering legacy register access, ACPI/PNP discovery, and a large DMI quirk database.  
Important symbols/configuration: mutable globals for data/command ports and IRQs; `i8042_dmi_quirk_table[]` drives flags such as `SERIO_QUIRK_NOMUX`, `NOLOOP`, `RESET_ALWAYS`, `FORCENORESTORE`; PNP probes fill firmware IDs and fwnode state.  
Dependencies/integration: included by `i8042.h`; writes global policy knobs defined in `i8042.c` (`i8042_nomux`, `i8042_nopnp`, `i8042_reset`, etc.); uses DMI, PNP, ACPI, and x86 legacy presence checks.  
Risks/study notes: first-match DMI ordering is behavior-critical; this header carries substantial runtime logic and global state, not just constants; study `i8042_pnp_init()` and `i8042_check_quirks()` first because they decide most platform-specific behavior before controller probing.
