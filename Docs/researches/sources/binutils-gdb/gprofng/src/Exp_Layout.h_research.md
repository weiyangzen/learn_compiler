# Research: sources/binutils-gdb/gprofng/src/Exp_Layout.h

Source group: `group-000467-b6b28dd2377f`
Grouped report: `Docs/researches/groups/group-000467-b6b28dd2377f_research.md`

## `sources/binutils-gdb/gprofng/src/Exp_Layout.h`
- Purpose: declarations for packet-layout support types used by experiment readers and table/view code.
- Important symbols/configuration: `PrUsage` exposes decoded timing/counter fields and size/bind helpers; `CommonPacket` defines shared per-sample metadata and stack accessors; `FramePacket` models captured stacks, Java stack encoding (`bci`, method pairs), and truncation/leaf markers.
- Dependencies: system time/types headers plus project `dbe_types.h`, `gp-experiment.h`, `data_pckts.h`, `ABS.h`, `Data_window.h`, `Histable.h`, `vec.h`.
- Integration role: common data model for readers and higher-level analyses that interpret stack samples and resource-usage packets.
- Risks: nearly all members are raw pointers with implicit ownership/lifetime; `FramePacket` has no constructor here, so callers must initialize all fields before using helpers like `stackSize()` or `isTruncatedStack()`.
- Study notes: `CommonPacket` is explicitly labeled “use only for RacePacket”; `FramePacket` helper methods reveal the serialized Java stack convention and special marker values (`SP_LEAF_CHECK_MARKER`, `SP_TRUNC_STACK_MARKER`, `SP_FAILED_UNWIND_MARKER`).
