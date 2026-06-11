# Research: sources/bpf-next/tools/testing/selftests/bpf/vmtest.sh

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/vmtest.sh`
Purpose: end-to-end VM harness for building a kernel + BPF selftests, preparing/updating a rootfs image, injecting the selftests, booting QEMU, and collecting logs/exit status. Important configuration covers platform-specific QEMU/kernel paths, rootfs download from libbpf CI, generated init script `S50-startup`, incremental Kconfig caching, and environment overrides like `PLATFORM`, `CROSS_COMPILE`, `O`, and `KBUILD_OUTPUT`. Integration role: operational wrapper for running selftests in a VM close to CI conditions. Risks/study notes: heavy dependence on `sudo`, rootfs format, QEMU availability, and current CI index layout; there are also a few shell-scope rough edges where function-local variables are implicitly relied on.
