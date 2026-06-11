# Research: sources/bpf-next/scripts/gdb/linux/vfs.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/vfs.py`
Small VFS helper module. `dentry_name()` recursively reconstructs a dentry path, `lx_dentry_name` exposes it as a GDB function, and `lx_i_dentry` returns the first dentry alias for an inode. Dependencies are only `utils` and cached `struct dentry`. Risks are limited to recursion on malformed trees and the fact that inode-to-dentry lookup only returns one alias.
