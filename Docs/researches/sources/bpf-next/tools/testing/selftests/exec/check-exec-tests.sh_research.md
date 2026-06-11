# Research: sources/bpf-next/tools/testing/selftests/exec/check-exec-tests.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/exec/check-exec-tests.sh`
Purpose: KTAP shell test for the sample `inc` interpreter under various securebits configurations controlling executable-file and interactive-script restrictions. Important symbols: `exec_direct`, `exec_indirect`, `exec_stdin_reg`, `exec_stdin_pipe`, `exec_argument`, `exec_interactive` probe execution pathways; `./set-exec -f/-i/-fi --` toggles the policy under test; 28 planned KTAP checks cover default and restricted modes. Dependencies: `inc`, `set-exec`, generated `script-exec.inc` / `script-noexec.inc`, `ktap_helpers.sh`. Integration role: higher-level behavioral validation layered on the kernel feature tested more directly in `check-exec.c`. Risks/study notes: relies on exact exit codes (`0`, `1`, `126`) and stderr suppression.
