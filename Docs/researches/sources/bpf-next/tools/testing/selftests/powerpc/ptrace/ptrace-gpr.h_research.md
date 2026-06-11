# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-gpr.h

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-gpr.h`
Purpose: shared constants and validation helpers for GPR/FPR ptrace tests. Important symbols/config: sample scalar/FPR constants plus `validate_gpr()`, `validate_fpr()`, and `validate_fpr_double()`. Integration role: keeps register-value checks simple and reusable across normal and TM ptrace tests. Risks/study notes: like `child.h`, this header defines non-`static` functions directly, which would cause duplicate symbols if linked into one binary from multiple TUs.
