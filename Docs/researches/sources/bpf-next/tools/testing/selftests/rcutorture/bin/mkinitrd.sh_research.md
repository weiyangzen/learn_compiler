# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/mkinitrd.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/mkinitrd.sh`
- Purpose: creates a tiny static initrd with a looping `init` program if one does not already exist.
- Important symbols: generates `init.c`, prefers `nolibc` on supported arches and falls back to static libc, then strips the binary.
- Dependencies/integration: called by `kvm.sh` unless `--no-initrd` is used; consumes `CROSS_COMPILE`.
- Risks/study notes: generated init just prints argv and loops with light userspace activity; build success depends on static toolchain support.
