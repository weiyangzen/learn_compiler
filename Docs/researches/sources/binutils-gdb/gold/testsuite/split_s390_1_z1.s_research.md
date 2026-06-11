# Research: sources/binutils-gdb/gold/testsuite/split_s390_1_z1.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390_1_z1.s`
- Purpose: z/Architecture unconditional split-stack call pattern using descriptor data in `.rodata`.
- Symbols/config: `larl %r1,.L1`, `jg __morestack`, payload words including size and continuation offset. Role: exercises thunk data rewriting. Risk/study: magic constants are expected transformed stack requirements.
