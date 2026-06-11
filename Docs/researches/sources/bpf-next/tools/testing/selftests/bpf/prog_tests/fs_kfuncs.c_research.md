# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fs_kfuncs.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fs_kfuncs.c`
Purpose: tests filesystem-related kfuncs for xattr read/set/remove and fs-verity measurement from BPF hooks. Important symbols are `test_get_xattr()`, `test_set_remove_xattr()`, `test_fsverity()`, `value_foo`, and the BSS booleans recording allowed/denied operations. Dependencies: local filesystem support for xattrs and fs-verity, three skeletons, `setxattr/getxattr`, and `FS_IOC_ENABLE_VERITY`/`FS_IOC_MEASURE_VERITY`. Risks/study notes: many paths legitimately skip on unsupported filesystems; this is a mix of runtime policy validation and BPF-to-VFS integration.
