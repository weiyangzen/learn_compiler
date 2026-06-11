# Research: sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_inherit_test.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_inherit_test.c`
Purpose: verify DSCR inheritance across plain `fork()`. The parent iterates DSCR values, alternates setter paths, and the child immediately checks both privileged and user-visible reads. Integration is a simpler counterpart to the exec test; the main study point is that DSCR state is expected to be copied into the child process image.
