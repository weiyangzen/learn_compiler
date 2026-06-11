# Research: sources/bpf-next/tools/testing/selftests/powerpc/include/pkeys.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/include/pkeys.h`
Purpose: helper layer for PowerPC protection keys tests, including userspace AMR manipulation and raw syscalls. Important content is corrected `PKEY_*` constants, AMR helpers `pkeyreg_get/set`, syscall wrappers `sys_pkey_*`, `pkeys_unsupported()`, and the `siginfo_pkey()` compatibility accessor. Integration is with pkey-oriented tests not shown here; study note is that it works around libc drift and assumes Hash MMU support.
