# Research: sources/bpf-next/include/soc/at91/at91sam9_ddrsdr.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/at91/at91sam9_ddrsdr.h`
Pure register-definition header for the AT91 DDR/SDR SDRAM controller. It enumerates register offsets (`MR`, `RTR`, `CR`, `T0PR`, `LPR`, `MDR`, etc.) and detailed bitfield masks/encodings for memory geometry, timings, power states, DLL, and write protection.

Its integration role is board init and memory-controller programming. There are no functions; consumers build register values from the macros. Risks are heavy SoC-specific overlap in encodings (`NC_*` differ between SDR and DDR use), plus many `[SAM9 Only]` fields that must not be applied blindly across parts. Study note: this is configuration-source material for low-level DDR bring-up.
