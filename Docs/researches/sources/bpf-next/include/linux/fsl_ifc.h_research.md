# Research: sources/bpf-next/include/linux/fsl_ifc.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl_ifc.h`
Purpose: comprehensive Freescale Integrated Flash Controller register/bitfield definition and controller API.
Key symbols/config: IFC version constants; large sets of `CSPR`, `CSOR`, NAND/NOR/GPCM event/control bit macros; NAND FIR opcode enum; packed register block structs for global/runtime/NAND/NOR/GPCM spaces; controller locator helpers; `struct fsl_ifc_ctrl`; endian-aware `ifc_in/out{8,16,32}` using global `fsl_ifc_ctrl_dev`.
Dependencies/integration: NAND/NOR/GPCM flash drivers, OF/platform discovery, IRQ handling, waitqueues, and global singleton controller state.
Risks/study notes: this header is hardware-heavy and easy to misuse because many macros encode shifted values rather than masks-only. Accessors depend on global `fsl_ifc_ctrl_dev->little_endian`; using them before controller init would be unsafe.
