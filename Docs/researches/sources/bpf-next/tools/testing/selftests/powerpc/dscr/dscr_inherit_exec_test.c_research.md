# Research: sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_inherit_exec_test.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_inherit_exec_test.c`
Purpose: verify DSCR inheritance across `fork()` followed by `exec()`. Important pieces are `do_exec()` validating the inherited DSCR, the parent loop alternating between user and privileged setters, and reexec via `execlp(prog, prog, "exec", dscr_str, NULL)`. Integration depends on self-reexecution and DSCR helpers; risk is that the test skips only on missing DSCR support, not on sysfs default collision beyond an explicit `continue`.
