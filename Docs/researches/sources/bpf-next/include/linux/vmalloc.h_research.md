# Research: sources/bpf-next/include/linux/vmalloc.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/vmalloc.h`
Public/internal vmalloc/vmap interface: flags for `vm_struct`, metadata structures (`vm_struct`, `vmap_area`), high-level allocators (`vmalloc`, `vzalloc`, `vmap`, `vunmap`), and low-level area management APIs. Notable details are the `*_noprof` functions wrapped by `alloc_hooks`, architecture override hooks for huge-vmap support, `get_vm_area_size()` subtracting the guard page unless `VM_NO_GUARD` is set, and MMU/SMP-dependent helpers such as `pcpu_get_vm_areas()`. Dependencies span page-table types, rbtrees, notifier hooks, and arch `asm/vmalloc.h`; study the flag semantics carefully because misusing `VM_NO_GUARD`, `VM_FLUSH_RESET_PERMS`, or huge-vmap assumptions can create subtle safety or teardown bugs.
