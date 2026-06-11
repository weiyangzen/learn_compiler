# Research: sources/binutils-gdb/gdb/gnu-nat-mig.h

Source group: `group-000312-b6eb4dd60fbd`
Grouped report: `Docs/researches/groups/group-000312-b6eb4dd60fbd_research.md`

## `sources/binutils-gdb/gdb/gnu-nat-mig.h`
- Purpose: declarations for Mach Interface Generator server entry points used by the GNU/Hurd native target.
- Important symbols/configuration: `exc_server`, `msg_reply_server`, `notify_server`, `process_reply_server`.
- Dependencies: Mach message headers (`<mach/boolean.h>`, `<mach/message.h>`).
- Integration role: lets `gnu-nat.c` dispatch received Mach messages through generated MIG server demultiplexers.
- Risks: interface must match generated MIG stubs exactly; any signature drift breaks message handling at runtime.
- Study notes: this file is only the bridge; the real behavior is in MIG-generated `_S.h`/`_U.h` stubs plus handler functions implemented in `gnu-nat.c`.
