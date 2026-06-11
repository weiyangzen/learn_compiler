# Research: sources/bpf-next/fs/proc/self.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/self.c`
- Purpose: creates `/proc/self` as a dynamic symlink to the current task’s TGID in the mount’s pid namespace.
- Important symbols/config: `proc_self_get_link()`, `proc_setup_self()`, `proc_self_init()`, global `self_inum`.
- Dependencies/integration: uses `proc_pid_ns(inode->i_sb)`, `task_tgid_nr_ns()`, delayed-call cleanup via `kfree_link`, and mount setup from `root.c`.
- Risks/study notes: allocation uses `GFP_ATOMIC` when `dentry == NULL`, matching RCU/pathwalk constraints for `->get_link`. The generated path is numeric only and namespace-relative.
