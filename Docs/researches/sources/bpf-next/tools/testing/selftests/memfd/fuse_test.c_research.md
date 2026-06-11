# Research: sources/bpf-next/tools/testing/selftests/memfd/fuse_test.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/memfd/fuse_test.c`
Purpose: targeted race test between memfd sealing (`F_SEAL_WRITE`) and in-flight pinned writes caused by reading from delayed FUSE into a memfd mapping.

Important symbols/configuration: memfd helpers `mfd_assert_*`, global `global_mfd/global_p`, `sealing_thread_fn()` using `clone(CLONE_FILES|CLONE_FS|CLONE_VM)` to race sealing, `mfd_busy_add_seals()` expecting `EBUSY`, and final zero/nonzero-content checks.

Dependencies: memfd syscall/seals ABI, FUSE mount created externally, `clone`, `mmap`, `read`, hugetlb mode via shared helpers.

Integration role: regression coverage for GUP-pinning interactions with memfd sealing.

Risks: timing-sensitive by design; comments acknowledge future kernels may legitimately allow the first seal attempt to succeed; stack allocated for `clone()` is leaked.

Study notes: `was_sealed` records whether sealing had already happened by read completion, and final content expectations branch on that to tolerate future kernel strategies.
