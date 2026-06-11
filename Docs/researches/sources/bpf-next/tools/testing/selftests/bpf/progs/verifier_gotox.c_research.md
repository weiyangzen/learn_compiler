# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_gotox.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_gotox.c`
- Purpose: tests indirect jump-table based `BPF_JA|BPF_X` (“gotox”) verification rules.
- Important symbols/config: macros build `.jumptables` sections and programs for valid reserved fields, missing jump tables, wrong target register type, invalid read sizes, misalignment, OOB accesses, write prohibition, use from different registers, subprog-boundary checks, and duplicate jump-table entries.
- Dependencies/integration: arch-gated to x86/arm64/powerpc; uses raw instruction injection via `BPF_RAW_INSN` and special `.jumptables` sections.
- Risks/study notes: the verifier treats jump tables as read-only instruction arrays with strict 8-byte aligned loads and subprog-local target constraints. This file is ABI/tooling-relevant because it depends on section layout and loader interpretation, not just instruction semantics.
