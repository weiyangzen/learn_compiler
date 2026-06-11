# Research: sources/bpf-next/tools/testing/selftests/timens/vfork_exec.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timens/vfork_exec.c`
Purpose: verifies time namespace stability across `vfork()+exec` and across threads. Important symbols are `OFFSET`, `check()`, `check_in_thread()`, and the child self-reexec path through `/proc/self/exe`. Integration role: covers a delicate process-creation path where parent address space is shared until exec. Risks/study notes: it manipulates `ksft_cnt.ksft_pass` directly in the reexec path, which is a low-level harness detail rather than a high-level API.
