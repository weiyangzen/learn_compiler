# Research: sources/bpf-next/drivers/input/mouse/trackpoint.h

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/mouse/trackpoint.h`
- Purpose: protocol constants, register addresses, defaults, and private state definition for TrackPoint support.
- Important symbols/config: command opcodes (`TP_COMMAND`, `TP_READ_ID`, `TP_WRITE_MEM`, `TP_TOGGLE`), RAM/register locations (`TP_SENS`, `TP_SPEED`, etc.), toggle masks, default values (`TP_DEF_*`), `MAKE_PS2_CMD`, and `struct trackpoint_data`.
- Dependencies/integration/risk: tightly coupled to `trackpoint.c`; the aliasing of some register addresses for different semantics and heavy use of magic values means spec drift or wrong variant interpretation could directly misprogram hardware behavior.
