# Research: sources/bpf-next/samples/bpf/tracex4.bpf.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tracex4.bpf.c`
- Purpose: memory-allocation lifetime tracker using allocation/free kprobes.
- Key pieces: `my_map` records `ptr -> { alloc_time_ns, caller_ip }`; `kretprobe/kmem_cache_alloc_node_noprof` inserts records using `PT_REGS_RC(ctx)` plus `BPF_KRETPROBE_READ_RET_IP`; `kprobe/kmem_cache_free` deletes records by freed pointer.
- Integration/risk/study notes: paired with `tracex4_user.c`; depends on specific allocator symbol names and unstable kprobe ABIs; it tracks raw kernel pointers in a large hash map, so it is diagnostic/demo code rather than something suited for production exposure.
