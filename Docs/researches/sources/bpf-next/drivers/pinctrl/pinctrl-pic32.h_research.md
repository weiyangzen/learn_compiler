# Research: sources/bpf-next/drivers/pinctrl/pinctrl-pic32.h

Source group: `group-003021-14b590216d8c`
Grouped report: `Docs/researches/groups/group-003021-14b590216d8c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-pic32.h`
- Purpose: register map header for the PIC32 pinctrl/gpio driver, defining offsets for per-port GPIO registers and PPS input/output selection registers.
- Important symbols: port register offsets (`ANSEL_REG`, `TRIS_REG`, `PORT_REG`, `ODCU_REG`, `CN*`), PPS input selectors (`INT1R`..`REFCLKI4R`), and PPS output selectors (`RPA14R`..`RPG9R`).
- Dependencies/integration: consumed directly by `pinctrl-pic32.c`; these constants are ABI-relevant because the C file writes them as raw MMIO offsets.
- Risks: the header is pure numeric mapping, so any SoC-variant mismatch would misprogram hardware without type-level protection. There is no namespacing beyond macros, and no compile-time validation against the pin tables.
- Study notes: use this file alongside `pic32_groups[]`: each `muxreg` field in the group table is one of these offsets, and the GPIO helpers use the port-register block constants.
