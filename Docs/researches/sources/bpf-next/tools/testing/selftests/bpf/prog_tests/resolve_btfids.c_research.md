# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/resolve_btfids.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/resolve_btfids.c`
- Purpose: validates compile-time BTF ID macros (`BTF_ID_LIST`, `BTF_SET_START`, etc.) against actual IDs parsed from a test BTF blob.
- Key symbols/config: `test_symbols[]` is the expected symbol table; local/global BTF ID lists and a BTF set are emitted in C/asm; `resolve_symbols()` parses `resolve_btfids.test.o.BTF` and populates IDs by kind/name matching.
- Dependencies/integration: `bpf/btf.h`, kernel BTF ID macros from `<linux/btf_ids.h>`, raw BTF parsing APIs, linker/section layout via inline asm alignment.
- Risks/study notes: ABI/build-tooling oriented rather than runtime; a good file for understanding how generated `.BTF_ids` metadata is validated from userspace.
