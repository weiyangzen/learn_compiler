# Research: sources/bpf-next/tools/testing/selftests/proc/proc-pid-vm.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-pid-vm.c`
- Purpose: x86_64-focused selftest that fabricates a tiny one-page ELF, executes it from an unnamed tmpfile, has it unmap almost everything, then validates multiple `/proc/$pid/*` VM views and `PROCMAP_QUERY`.
- Important symbols: `make_private_tmp()` isolates mounts; `make_exe()` writes an ELF64 header + phdr + raw `payload`; `vsyscall()` probes extra VMA expectations; main validates `/proc/$pid/maps`, `smaps`, `smaps_rollup`, `statm`, and `ioctl(PROCMAP_QUERY)`.
- Dependencies/integration: depends on x86_64 ELF layout constants, `execveat(AT_EMPTY_PATH)`, tmpfs `/tmp`, procfs formatting, `linux/fs.h` query ABI, and optional vsyscall presence.
- Risks/study notes: heavily ABI-coupled and architecture-specific; many assertions are exact string/layout checks, including fixed `MAPS_OFFSET`; useful for studying procfs VM-reporting contracts and the new procmap ioctl.
