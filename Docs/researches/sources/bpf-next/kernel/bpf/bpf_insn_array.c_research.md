# Research: sources/bpf-next/kernel/bpf/bpf_insn_array.c

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/bpf/bpf_insn_array.c`
- Purpose: implements `BPF_MAP_TYPE_INSN_ARRAY`, a read-only-from-BPF jump-table style map used to track instruction offsets and JITed instruction pointers.
- Important symbols: `struct bpf_insn_array`, `insn_array_map_ops`, lifecycle helpers `bpf_insn_array_init()`, `bpf_insn_array_ready()`, `bpf_insn_array_release()`, offset maintenance `bpf_insn_array_adjust*()`, and JIT hookup `bpf_prog_update_insn_ptrs()`.
- Layout: stores `values[]` plus a parallel `ips[]` array in one allocation; `map_direct_value_addr` exposes `ips` as the BPF-visible direct-value base.
- Dependencies: generic map allocation and BTF hooks; later integration with verifier/JIT code that mutates `xlated_off` and fills `jitted_off`/`ips`.
- Integration role: lets one frozen map describe selected program instruction sites and later resolve them to translated and JITed addresses.
- Risks: only one program may use a map at a time (`atomic_xchg(&used, 1)`); offsets must not point into the second half of `ldimm64`; initialization requires frozen map state.
- Study notes: distinguish `orig_off`, `xlated_off`, and `jitted_off`; this file mostly manages bookkeeping, while external verifier/JIT code supplies translations.
