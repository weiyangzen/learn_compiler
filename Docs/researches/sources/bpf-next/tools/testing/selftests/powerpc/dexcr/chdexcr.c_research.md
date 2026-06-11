# Research: sources/bpf-next/tools/testing/selftests/powerpc/dexcr/chdexcr.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/chdexcr.c`
Purpose: CLI wrapper that sets DEXCR on-exec prctl bits before `execvp()` of a target program. Important pieces are option parsing by string prefix, the `aspects[]` table from `dexcr.h`, and `pr_set_dexcr()` calls with `PR_PPC_DEXCR_CTRL_SET_ONEXEC` or `CLEAR_ONEXEC`. Integration role is tool-like rather than a test binary; study notes are that unsupported aspects are filtered by `prctl == -1` and unknown options are fatal.
