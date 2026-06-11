# Research: sources/bpf-next/include/linux/mfd/ntxec.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/ntxec.h`
Purpose: minimal shared definitions for the Netronix embedded controller.

Important symbols/configuration: `struct ntxec` just carries `device` and `regmap` pointers. `ntxec_reg8()` is the notable helper: it converts an 8-bit register payload into the high byte of a 16-bit big-endian transport word. The three `NTXEC_VERSION_*` macros name known firmware versions and the devices/features they were seen with.

Dependencies: only `linux/types.h` is included; `struct device` and `struct regmap` are forward-declared.

Integration role: this is a tiny cross-driver helper header for EC-backed MFD clients, especially around mixed-width register access and firmware quirk matching.

Risks: `ntxec_reg8()` is only correct for the specific “8 significant bits in the first transmitted byte” register class described in the comment. Applying it to actual 16-bit registers or little-endian data would corrupt accesses.

Study notes: the header deliberately avoids exposing a full register map. Version constants are likely the main basis for model/feature branching.
