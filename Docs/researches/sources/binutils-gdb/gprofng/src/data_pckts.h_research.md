# Research: sources/binutils-gdb/gprofng/src/data_pckts.h

Source group: `group-000473-dd5cb609e14a`
Grouped report: `Docs/researches/groups/group-000473-dd5cb609e14a_research.md`

## `sources/binutils-gdb/gprofng/src/data_pckts.h`
This header defines the on-disk/in-memory packet formats used in experiments, so it is one of the most ABI-sensitive files in the set. Important symbols include address-size typedefs (`Vaddr_type`, `Size_type`), packet enums (`Pckt_type`, `Info_type`), packet headers (`CM_Packet`, `Common_packet`, `Frame_packet`, `Uid_packet`), state-model enums for LMS/heap/I/O/OpenMP/MPI, dyntext record formats, and archive packet layouts like `ARCH_jclass`/`ARCH_jmethod`. Dependencies are `pthread`, fixed-width integers, `gp-defs.h`, and `gp-time.h`, and the file integrates collector modules, experiment writers, and analyzers around a shared binary contract. Risks are cross-platform layout/bitfield assumptions, versioning pressure when extending enums/records, and comments that reveal compatibility constraints such as “append new types only.”
