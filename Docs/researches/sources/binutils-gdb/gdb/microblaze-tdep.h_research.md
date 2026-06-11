# Research: sources/binutils-gdb/gdb/microblaze-tdep.h

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/microblaze-tdep.h`
- Purpose: shared declarations for MicroBlaze target support.
- Important symbols/config: `microblaze_regnum` enum defines canonical register numbering and special aliases (`SP`, return value, arg regs, core-reg count); `microblaze_frame_cache` carries frame analysis results; `MICROBLAZE_REGISTER_SIZE` and `MICROBLAZE_BREAKPOINT` define ABI constants.
- Dependencies: `gdbarch.h` and consumers in the corresponding `.c` files.
- Integration role: stable local contract between generic architecture wiring and MicroBlaze-specific runtime logic.
- Risks: enum values are ABI-critical for remote packets, unwinding, and register access; `MICROBLAZE_NUM_CORE_REGS` is derived mid-enum and used by target-description validation.
- Study notes: keep this open while reading `microblaze-tdep.c`; most magic register numbers there resolve to this enum.
