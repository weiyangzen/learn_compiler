# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/basic.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/basic.c`
- Purpose: minimal verifier sanity cases for empty programs and missing/invalid exits.
- Important symbols/config: cases `"empty prog"`, `"only exit insn"`, `"no bpf_exit"` with expected verifier error strings.
- Dependencies/integration: foundational harness fragment.
- Risks/study notes: shows that even a lone `EXIT` is rejected if `R0` was never initialized.
