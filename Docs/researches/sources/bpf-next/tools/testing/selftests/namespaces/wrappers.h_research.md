# Research: sources/bpf-next/tools/testing/selftests/namespaces/wrappers.h

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/wrappers.h`
- Purpose: local ABI shim for the `listns` syscall.
- Important symbols/config: hard-coded `__NR_listns` fallbacks for alpha and MIPS ABIs, defaulting to `470` elsewhere; `sys_listns()` is a thin `syscall()` wrapper over `struct ns_id_req`.
- Dependencies/integration: included by most namespace tests here so they can exercise a newer syscall before libc exposes a stable wrapper.
- Risks/study notes: the syscall-number table is architecture-sensitive and incomplete by design. Callers usually store the return value in `ssize_t`, but the wrapper returns `int`, so the interface is assuming kernel results stay within that range.
