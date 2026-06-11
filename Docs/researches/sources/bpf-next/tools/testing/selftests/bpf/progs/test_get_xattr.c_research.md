# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_get_xattr.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_get_xattr.c`
Sleepable LSM selftest for `bpf_get_file_xattr()` and `bpf_get_dentry_xattr()`. Important symbols are the candidate `xattr_names`, `expected_value`, `value1/value2` buffers, and the two hooks (`file_open`, `inode_getxattr`) that stop once a matching xattr returns the expected length and contents. It integrates with fs/xattr kfunc tests; note that the inode hook deliberately returns `-EINVAL` after success to force user-space-visible failure.
