# Research: sources/bpf-next/tools/testing/selftests/mm/gup_longterm.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/gup_longterm.c`
- Purpose: matrix test for long-term GUP/FOLL_PIN behavior on file-backed mappings, especially whether writable long-term pins are permitted on specific filesystems.
- Important symbols/config: `enum test_type` distinguishes RO/RW, fast/non-fast, and optional io_uring buffer registration; `do_test()` is the core decision engine; `fs_is_unknown()` and `fs_supports_writable_longterm_pinning()` encode expected filesystem policy; `test_cases[]` expands scenarios over `MAP_SHARED`/`MAP_PRIVATE`.
- Dependencies: `local_config.h` gates `liburing`; kernel UAPI `mm/gup_test.h`; `vm_util.h` for hugepage-size discovery; `memfd_create`, `tmpfile`, `mkstemp`, hugetlb memfd.
- Integration role: drives `/sys/kernel/debug/gup_test` ioctl `PIN_LONGTERM_TEST_START/STOP` and, optionally, `io_uring_register_buffers()` as two user-visible entry points into long-term pinning.
- Risks: behavior is filesystem-sensitive and intentionally treats “unknown fs” as skip for shared writable tests; hugetlb coverage can skip for lack of huge pages; there is a typo in one message (`(EINVAL)n`) but not logic-critical.
- Study notes: the core policy encoded here is “RO pins and private mappings should work; shared writable long-term pins should only work on special filesystems like tmpfs/hugetlbfs”.
