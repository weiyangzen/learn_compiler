# Research: sources/bpf-next/include/linux/mfd/twl.h

Source group: `group-003781-a9985030d8a6`
Grouped report: `Docs/researches/groups/group-003781-a9985030d8a6_research.md`

## `sources/bpf-next/include/linux/mfd/twl.h`
- Purpose: umbrella shared header for TWL4030/TWL5030/TWL6030 family MFD devices, spanning module IDs, I2C accessors, interrupt routing, power-bus scripting, and board data.
- Important symbols: module enums, `twl_i2c_*` helpers, interrupt offsets/masks, `TWL_CLASS_IS()` helpers, power-bus message macros, and many platform-data structs (`gpio`, `madc`, `usb`, `power`, `audio`, regulator features).
- Dependencies/integration: this is the central cross-subsystem contract for TWL MFD children; most child drivers reference this header rather than private register headers.
- Risks: enormous namespace and multi-generation variant mixing; many offsets are only meaningful with a matching module ID; broad inclusion increases collision risk.
- Study notes: the core abstraction is `{module id, relative register}` translated by the TWL core into bus/register accesses.
