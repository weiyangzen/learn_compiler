# Research: sources/bpf-next/mm/bpf_memcontrol.c

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/mm/bpf_memcontrol.c`
- Purpose: exposes memcg-related BPF kfuncs and registers them in BTF for BPF programs.
- Important symbols: acquisition/release helpers `bpf_get_root_mem_cgroup()`, `bpf_get_mem_cgroup()`, `bpf_put_mem_cgroup()`; read helpers `bpf_mem_cgroup_vm_events()`, `bpf_mem_cgroup_usage()`, `bpf_mem_cgroup_memory_events()`, `bpf_mem_cgroup_page_state()`; action helper `bpf_mem_cgroup_flush_stats()`. `BTF_ID_FLAGS` annotate acquire/release/nullability/RCU/sleepable semantics.
- Dependencies: memcg core (`root_mem_cgroup`, `css_tryget`, `page_counter_read`, `memcg_events`, `mem_cgroup_flush_stats`) and BPF kfunc registration APIs.
- Integration role: provides a typed, verifier-visible bridge from BPF programs to memory-cgroup state, registered for `BPF_PROG_TYPE_UNSPEC` at `late_initcall`.
- Risks: refcount/RCU semantics matter. `bpf_get_mem_cgroup()` may switch from another controller’s `css` to the memcg `css` under RCU, then takes a ref; callers must balance with `bpf_put_mem_cgroup()`. Some functions return `-1UL` on invalid enum/index rather than an error code object.
- Study notes: this file is a good example of kernel BPF API design: small wrappers, explicit ownership semantics in BTF metadata, and careful accommodation of cross-controller `css` inputs.
