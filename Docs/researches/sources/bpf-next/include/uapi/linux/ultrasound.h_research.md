# Research: sources/bpf-next/include/uapi/linux/ultrasound.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/ultrasound.h`
Legacy OSS/Gravis Ultrasound programming macros. It defines private sequencer command IDs (`_GUS_*`) and high-level macros (`GUS_VOICEON`, `GUS_RAMPRANGE`, etc.) that emit packed 8-byte private sequencer events via external sequencer buffer macros. Integration is entirely macro-based and assumes surrounding OSS sequencer context (`_SEQ_NEEDBUF`, `_seqbuf`, `SEQ_PRIVATE`). Risks are high hidden dependencies, no type safety, endianness/alignment assumptions when writing `unsigned short` into byte buffers, and obsolete command paths.
