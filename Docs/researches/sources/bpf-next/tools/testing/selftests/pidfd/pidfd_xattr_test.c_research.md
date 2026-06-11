# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd_xattr_test.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_xattr_test.c`
Purpose: verify pidfs extended attributes can be set, listed, fetched, removed, and reopened persistently via a fresh pidfd. The fixture creates a child in new user/pid namespaces; tests exercise `fsetxattr`, `fgetxattr`, `flistxattr`, and `fremovexattr`, including a reopen-after-close persistence check. Integration depends on pidfd support for xattrs plus `sys_pidfd_open`; study risk is that this test assumes trusted xattrs are permitted in the environment and contains a syntactic oddity in one `ASSERT_EQ(..., 0)` line that would matter during compilation review.
