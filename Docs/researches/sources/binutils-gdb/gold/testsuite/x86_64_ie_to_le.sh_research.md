# Research: sources/binutils-gdb/gold/testsuite/x86_64_ie_to_le.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_ie_to_le.sh`
- Purpose: validates IE-to-LE relaxation across all encoded forms in the fixture.
- Deps/role: `grep` for immediate `add/mov` replacements including `{nf}` forms and multi-register syntax. Risk/study: purely textual oracle; any disassembler syntax change would matter.
