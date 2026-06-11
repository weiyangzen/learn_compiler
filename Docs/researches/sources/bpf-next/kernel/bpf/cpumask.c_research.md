# Research: sources/bpf-next/kernel/bpf/cpumask.c

Source group: `group-003902-7b6d28da16f9`
Grouped report: `Docs/researches/groups/group-003902-7b6d28da16f9_research.md`

## `sources/bpf-next/kernel/bpf/cpumask.c`
- Purpose: exposes a refcounted `struct bpf_cpumask` plus cpumask query/mutation kfuncs to BPF programs.
- Important symbols: `struct bpf_cpumask`, `bpf_cpumask_ma`, `bpf_cpumask_create/acquire/release`, `bpf_cpumask_populate`, `cpumask_kfunc_btf_ids`, `cpumask_kfunc_init`.
- Configuration/details: embeds `cpumask_t` directly instead of `cpumask_var_t` to keep verifier-visible layout stable across `CONFIG_CPUMASK_OFFSTACK`; `BUILD_BUG_ON` enforces `cpumask` at offset 0 so the wrapper can be cast to `struct cpumask`.
- Dependencies: Linux cpumask helpers, `bpf_mem_alloc` for non-blocking allocation and RCU-safe free, BTF kfunc registration, refcounting.
- Integration role: registers kfunc sets for tracing, struct_ops, and syscall BPF program types, and registers a destructor kfunc for `struct bpf_cpumask` kptrs.
- Risks: lifetime is entirely refcount-driven; misuse of acquire/release would leak or prematurely free. CPU-indexed mutators silently ignore `cpu >= nr_cpu_ids`. `bpf_cpumask_populate()` rejects undersized buffers and may reject unaligned input on arches without efficient unaligned access.
- Study notes: this file is mostly a verifier-safe wrapper layer over existing cpumask APIs, with the main design work in object layout, trusted-pointer expectations, and BTF metadata.
