# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_set_remove_xattr.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_set_remove_xattr.c`
Sleepable LSM selftest for mutating xattrs through `bpf_set_dentry_xattr()` and `bpf_remove_dentry_xattr()`, plus their locked variants via verifier fixup. Important symbols are the `security.bpf.foo/bar` and `security.selinux` names, `read_value`, success/failure booleans, and the `name_match_foo()` filter. It integrates as read/write xattr kfunc coverage and explicitly checks allowed vs disallowed namespaces.
