# Research: sources/bpf-next/tools/testing/selftests/exec/Makefile

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/exec/Makefile`
Purpose: build/install manifest for a large exec-related selftest suite, including binaries, scripts, symlinked/generated artifacts, and special PIE alignment variants. Important configuration: builds `execveat`, `non-regular`, `check-exec`, `false`, `inc`, `set-exec`, `load_address.*`, plus generated scripts and symlinks; links `-lcap`; exposes `Makefile` as a runtime dependency. Integration role: orchestrates a mix of C, shell, and Python exec-path tests with generated fixtures. Risks/study notes: several tests rely on generated side artifacts (`script`, symlinks, denatured copies), so build output layout matters.
