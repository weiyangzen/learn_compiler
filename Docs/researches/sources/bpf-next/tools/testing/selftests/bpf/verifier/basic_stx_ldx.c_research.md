# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/basic_stx_ldx.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/basic_stx_ldx.c`
- Purpose: negative tests for invalid register numbers in `STX`, `ST`, and `LDX`.
- Important symbols/config: explicit malformed encodings expecting errors like `"R15 is invalid"` and `"R11 is invalid"`.
- Dependencies/integration: harness fragment.
- Risks/study notes: purely instruction-decoding validation.
