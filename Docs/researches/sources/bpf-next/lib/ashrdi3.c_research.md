# Research: sources/bpf-next/lib/ashrdi3.c

Source group: `group-003956-8f5e4fa4ebed`
Grouped report: `Docs/researches/groups/group-003956-8f5e4fa4ebed_research.md`

## `sources/bpf-next/lib/ashrdi3.c`
- Purpose: libgcc-style helper implementing 64-bit arithmetic right shift with sign extension.
- Important symbols: `__ashrdi3(long long u, word_type b)`, also based on `DWunion`.
- Integration role: selected by `CONFIG_GENERIC_LIB_ASHRDI3`; exported for compiler runtime needs.
- Risks/study notes: the `bm <= 0` path explicitly sign-fills `w.s.high` from `uu.s.high >> 31`, then shifts the former high word into low. As with `ashldi3.c`, correctness here matters at ABI/runtime level because generated code may assume exact libgcc semantics.
