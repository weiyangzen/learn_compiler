# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf.h

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf.h`
- Purpose: generic RF calibration header.
- Important symbols/config: `enum pwrtrack_method` (`BBSWING`, `TXAGC`, `MIX_MODE`); callback typedefs for setting power, running LCK, and selecting swing tables; `struct txpwrtrack_cfg`; prototypes for the generic thermal tracking functions.
- Dependencies: used by both `HalPhyRf.c` and chip-specific `HalPhyRf_8723B.c`.
- Integration role: defines the callback contract between generic power tracking logic and chip-specific implementations.
- Risks: callback contract is concise but implicit; callers must fully populate `txpwrtrack_cfg`.
- Study notes: read this before `HalPhyRf.c` and `HalPhyRf_8723B.c` to understand the division of responsibility.
