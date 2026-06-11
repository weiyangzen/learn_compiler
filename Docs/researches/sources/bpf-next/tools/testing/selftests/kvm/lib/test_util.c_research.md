# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/test_util.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/test_util.c`
- Purpose: shared host-side utility layer for parsing, timing, sysfs/proc probing, backing-memory source metadata, string formatting, and a guest-usable PRNG.
- Important symbols/config: `expect_sigbus_jmpbuf`/handler, `new_guest_random_state()` and `guest_random_u32()`, `parse_size()`, timespec helpers, THP/NUMA/hugetlb probes, `vm_mem_backing_src_alias()` and `get_backing_src_pagesz()`, `atoi_paranoid()`, `strdup_printf()`, `sys_get_cur_clocksource()`.
- Dependencies/integration/risk/study notes: central support code for many tests; relies on `TEST_ASSERT/TEST_FAIL`, `/sys` and `/proc` file formats, Linux `MAP_HUGE_*` constants, and KVM mem-source enums from headers. Risks are environment sensitivity and abrupt exits/skips on missing kernel features. Study backing-source helpers and parser/assertion style because many tests build CLI and host capability logic on them.
