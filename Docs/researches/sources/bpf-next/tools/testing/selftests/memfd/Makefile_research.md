# Research: sources/bpf-next/tools/testing/selftests/memfd/Makefile

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/memfd/Makefile`
Purpose: build memfd syscall/sealing tests and FUSE-backed race tools.

Important symbols/configuration: `_FILE_OFFSET_BITS=64`, `TEST_GEN_PROGS := memfd_test`, `TEST_PROGS := run_fuse_test.sh run_hugetlbfs_test.sh`, `TEST_GEN_FILES := fuse_test fuse_mnt`; optional FUSE compiler/linker flags via `pkg-config`.

Dependencies: `../lib.mk`, FUSE development headers/libs.

Integration role: compiles both the main ABI test binary and support programs/scripts for special race scenarios.

Risks: fallback FUSE include/lib paths may not match distro layout; FUSE support is optional but build assumes some form is available.

Study notes: `fuse_mnt` and `fuse_test` are treated as generated files rather than standard `TEST_GEN_PROGS`.
