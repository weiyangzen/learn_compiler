# Research: sources/binutils-gdb/gdb/mn10300-tdep.h

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/mn10300-tdep.h`
- Purpose: shared MN10300 target header defining register numbers, `movm` bit masks, and private `gdbarch` tdep storage.
- Important symbols/config: `E_*_REGNUM` enum, `enum movm_register_bits`, `struct mn10300_gdbarch_tdep`, and `get_am33_mode`.
- Dependencies/integration: included by both generic and Linux-specific MN10300 files; `get_am33_mode` is the main branch point for AM33/AM33-2 behavior in prologue decoding and register naming.
- Risks/study notes: register numbering is ABI-critical and directly baked into corefile mappings and unwind logic. `frame_kind` is defined here but not used in the visible subset, suggesting historical or external consumers.
