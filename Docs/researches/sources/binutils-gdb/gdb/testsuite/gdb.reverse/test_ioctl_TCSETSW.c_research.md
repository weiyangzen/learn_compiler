# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/test_ioctl_TCSETSW.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/test_ioctl_TCSETSW.c`
Minimal ioctl-recognition target calling `tcsetattr(fd, TCSADRAIN, &term)` to induce the `TCSETSW` ioctl path. Return value correctness is intentionally irrelevant; integration is strictly about syscall decoding/recording.
