# Research: sources/bpf-next/include/linux/mfd/stmpe.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/stmpe.h`
Core STMPE MFD header with common ADC/touchscreen register helper macros, block/part enums, variant register-index indirection, master device state, and exported read/write/enable helpers. The `regs` indirection table is central: variant drivers must translate logical register roles into part-specific addresses through `STMPE_IDX_*`. Risk is variant complexity; generic code that skips the indirection layer will break on parts with relocated registers.
