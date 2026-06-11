# Research: sources/bpf-next/include/xen/interface/hvm/hvm_op.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/hvm/hvm_op.h`
Purpose: payload definitions for selected `HVMOP_*` hypercall subcommands. Important symbols are `HVMOP_set_param`, `HVMOP_get_param`, `struct xen_hvm_param`, `HVMOP_pagetable_dying`, `struct xen_hvm_pagetable_dying`, `enum hvmmem_type_t`, `HVMOP_get_mem_type`, and x86-only `HVMOP_set_evtchn_upcall_vector`; it depends on `xen/interface/xen.h` and integrates with HVM guest setup, memory typing, and event delivery. Risks/study notes: architecture guards change ABI surface, `aligned_u64`/padding preserve layout, and `mem_type`/vector structures are meant for hypercall exchange, so field widths must match exactly.
