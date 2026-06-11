# Research: sources/bpf-next/scripts/gendwarfksyms/examples/kabi.h

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gendwarfksyms/examples/kabi.h`
- Purpose: example/user-facing macro layer for embedding kABI rules and layout-preserving replacement patterns into C code.
- Important symbols: rule emitters `KABI_DECLONLY`, `KABI_ENUMERATOR_IGNORE`, `KABI_ENUMERATOR_VALUE`, `KABI_BYTE_SIZE`, `KABI_TYPE_STRING`; layout helpers `KABI_RESERVE`, `KABI_RESERVE_ARRAY`, `KABI_IGNORE`, `KABI_REPLACE`, `KABI_USE`, `KABI_USE2`, `KABI_USE_ARRAY`.
- Dependencies/integration: `___KABI_RULE` writes NUL-separated records into `.discard.gendwarfksyms.kabi_rules`, which `kabi.c` later parses. The union-based replace helpers use `_Static_assert` to enforce size/alignment compatibility.
- Risks/study notes: these macros only encode rules and basic layout assertions; they do not prove semantic ABI compatibility. The section format version is hard-coded in the string prefix `"1\0"`.
