# Research: sources/bpf-next/drivers/usb/misc/sisusbvga/sisusb_struct.h

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/sisusbvga/sisusb_struct.h`
- Purpose: structure/type definitions for SiS mode tables and the private mode-setting state used by the sisusbvga implementation.
- Important symbols/config: table-entry types `SiS_St`, `SiS_StandTable`, `SiS_Ext`, `SiS_Ext2`, `SiS_CRT1Table`, `SiS_VCLKData`, `SiS_ModeResInfo`, and runtime context `struct SiS_Private`.
- Dependencies: consumed by sisusb mode-setting code and the large static data tables in `sisusb_tables.h`.
- Integration role: provides typed views over register-programming tables, mode metadata, and per-instance register-base pointers used during VGA/CRT programming.
- Risks: these structs encode hardware magic values densely and without runtime validation; layout changes would ripple into every static table entry.
- Study notes: `SiS_Private` is essentially a register-programming context plus pointers into immutable mode tables, so understanding it is key before reading the implementation that applies those tables.
