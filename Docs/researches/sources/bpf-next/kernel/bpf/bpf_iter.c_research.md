# Research: sources/bpf-next/kernel/bpf/bpf_iter.c

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/bpf/bpf_iter.c`
- Purpose: core BPF iterator framework: target registration, link lifecycle, seq_file execution, and generic iterator helpers/kfuncs.
- Important symbols: target registry via `bpf_iter_reg_target()/bpf_iter_unreg_target()`, link attach path `bpf_iter_link_attach()`, seq setup `prepare_seq_file()`, custom reader `bpf_seq_read()`, runtime execution `bpf_iter_run_prog()`, helpers `bpf_for_each_map_elem`, `bpf_loop`, and numeric iterator kfuncs `bpf_iter_num_*`.
- Dependencies: seq_file, anon inodes, BPF link infrastructure, attach BTF IDs, target-provided `bpf_iter_reg` callbacks, RCU/migration handling for sleepable vs non-sleepable programs.
- Integration role: shared substrate for every concrete iterator target; map iterators can override `iter_seq_info`, other targets come from registered descriptors.
- Risks: seq semantics are specialized and capped (`MAX_ITER_OBJECTS`); `stop()` can run BPF and overflow handling is custom; link replacement validates type/attach identity but swaps programs under a global mutex.
- Study notes: split study into three layers: target registry, link/file plumbing, and per-object iteration semantics via `seq_ops` and `bpf_iter_meta`.
