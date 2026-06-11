# Research: sources/bpf-next/io_uring/bpf-ops.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/bpf-ops.c`
- Purpose: registers io_uring BPF struct-ops support and BPF-callable kfuncs.
- Important symbols: kfuncs `bpf_io_uring_submit_sqes()` and `bpf_io_uring_get_region()`, verifier hooks `bpf_io_is_valid_access()` / `bpf_io_btf_struct_access()`, struct-ops lifecycle `bpf_io_reg()/bpf_io_unreg()`, and `io_unregister_bpf_ops()`.
- Dependencies/integration: depends on BTF, BPF verifier/struct_ops infrastructure, io_uring ring internals (`io_submit_sqes`, mapped regions, loop params), and module init via `__initcall(io_uring_bpf_init)`.
- Risks/study notes: installation is limited to rings with `IORING_SETUP_DEFER_TASKRUN` and without SQPOLL/IOPOLL; locking uses both global `io_bpf_ctrl_mutex` and per-ring `uring_lock`.
