# Research: sources/bpf-next/tools/testing/selftests/net/ipv6_flowlabel_mgr.c

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ipv6_flowlabel_mgr.c`
- Purpose: management-plane test for `IPV6_FLOWLABEL_MGR`, covering label creation, sharing semantics, release, linger, and process/user visibility rules.
- Important symbols/configuration:
  - Helpers: `flowlabel_get()`, `flowlabel_put()`.
  - Test driver: `run_tests(int fd)` with verbose `explain()` and assertion wrappers `expect_pass` / `expect_fail`.
  - Exercises share modes `IPV6_FL_S_ANY`, `IPV6_FL_S_EXCL`, `IPV6_FL_S_USER`, `IPV6_FL_S_PROCESS`.
  - Optional long-running mode checks linger reuse after `FL_MIN_LINGER`.
- Dependencies/integration:
  - Invoked by `ipv6_flowlabel.sh` inside isolated namespaces.
  - Uses forked children to verify user/process scoping.
- Risks/notes:
  - Uses `setuid(USHRT_MAX)` to simulate another user; if that fails, the child test is skipped informally rather than hard-failed.
  - Assertions are inverted via `__expect(x)` macro style, so read carefully: `expect_pass()` expects syscall return 0, `expect_fail()` expects nonzero.
