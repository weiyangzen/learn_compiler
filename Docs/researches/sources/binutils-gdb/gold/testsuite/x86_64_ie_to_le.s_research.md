# Research: sources/binutils-gdb/gold/testsuite/x86_64_ie_to_le.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_ie_to_le.s`
- Purpose: x86-64 TLS fixture for IE-to-LE relaxation across many instruction forms.
- Symbols/config: uses `foo@gottpoff(%rip)` in `add/mov` variants, with and without `{nf}`, varied destinations and addressing forms; TLS variable `foo` in `.tdata`. Integration: linker should convert GOT-based accesses to immediate offsets. Risk/study: deliberately broad opcode/register coverage, including atypical registers.
