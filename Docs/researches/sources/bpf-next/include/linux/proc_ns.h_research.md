# Research: sources/bpf-next/include/linux/proc_ns.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/proc_ns.h`
Purpose: procfs namespace entry abstraction. Core pieces are `struct proc_ns_operations` (get/put/install/owner/get_parent hooks), exported namespace ops instances, namespace inode-number constants, `proc_alloc_inum()`/`proc_free_inum()`, and `get_proc_ns(inode)`. Integration is between procfs and namespace implementations; risk centers on CONFIG-dependent dummy inode allocation and the fact that `inode->i_private` is the namespace carrier ABI here.
