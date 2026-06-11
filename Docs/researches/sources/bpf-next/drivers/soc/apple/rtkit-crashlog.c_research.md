# Research: sources/bpf-next/drivers/soc/apple/rtkit-crashlog.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/apple/rtkit-crashlog.c`
- Purpose: parser/dumper for Apple RTKit crashlog buffers.
- Important symbols: section FourCC definitions, packed crashlog structs, per-section dump helpers (`*_dump_str`, `*_dump_mailbox`, `*_dump_regs`), and `apple_rtkit_crashlog_dump()`.
- Dependencies/config: RTKit internal header, ARM64 PSR mode constants with compile-test fallbacks, kernel logging.
- Integration role: invoked by `rtkit.c` after a crashlog buffer is copied out of shared memory.
- Risks: parsing trusts section sizes enough to advance `offset += section_size`; malformed logs can truncate or end early, though obvious header/size checks exist.
- Study notes: the footer is identified by another `CLHE` FourCC, not a separate explicit trailer struct.
