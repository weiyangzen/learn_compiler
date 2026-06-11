# Research: sources/binutils-gdb/sim/testsuite/h8300/subb.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/subb.s`
- Purpose: partial `sub.b` coverage for register-register and H8SX memory-destination forms with immediate and register byte sources.
- Important symbols/configuration: `pre_byte`, `byte_dest`, `post_byte` are used to observe post-inc/post-dec pointer effects. An `if (0)` block documents that immediate-to-reg8 form is illegal. Commented opcode words annotate intended encodings.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); tests both arithmetic result and address register side effects for auto-indexing modes.
- Risks: many result comments/checks appear inconsistent with arithmetic expectations because the file mutates `byte_dest` across cases and does not always restore it; this makes section independence weak. CCR coverage is incomplete in register-only cases (`fixme set ccr`).
- Study notes: useful mostly as an addressing-mode/encoding reference; less reliable as a standalone semantic oracle than `subx.s` or shift suites.
