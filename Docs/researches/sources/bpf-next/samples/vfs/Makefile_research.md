# Research: sources/bpf-next/samples/vfs/Makefile

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/vfs/Makefile`
- Purpose: builds VFS userspace sample programs `test-fsmount`, `test-statx`, `mountinfo`, and `test-list-all-mounts`.
- Important configuration: `userprogs-always-y` means these are always built for the samples target; `userccflags` injects selftests and `usr/include` headers.
- Dependencies/integration: depends on the kernel samples userspace build rules and shared headers under `tools/testing/selftests/` and generated UAPI headers in `usr/include`.
- Risks/study notes: build success assumes recent exported mount/statx UAPI definitions; the extra include path to selftests is required by `test-list-all-mounts.c` for `pidfd.h`.
