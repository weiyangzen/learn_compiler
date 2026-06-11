# Research: sources/bpf-next/kernel/bpf/cgroup_iter.c

Source group: `group-003901-5f14c9575b43`
Grouped report: `Docs/researches/groups/group-003901-5f14c9575b43_research.md`

## `sources/bpf-next/kernel/bpf/cgroup_iter.c`
- Purpose: implements the cgroup BPF iterator target and a small cgroup-subsys-state iterator kfunc API. Supports walking descendants pre/post order, ancestors, self-only, and children.
- Important symbols: `struct bpf_iter__cgroup` is the BPF-visible iterator context; seq operations `cgroup_iter_seq_start/next/stop/show` drive iteration while holding `cgroup_mutex`; `bpf_iter_attach_cgroup()` resolves the starting cgroup from fd/id/path and records traversal order.
- Integration role: registers iterator target `"cgroup"` via `bpf_iter_reg_target()` in `bpf_cgroup_iter_init()`, publishes BTF typing through `BTF_ID_LIST_GLOBAL_SINGLE`, emits fdinfo/link-info, and feeds programs through `bpf_iter_run_prog()`.
- Kfunc side: `bpf_iter_css_new()`, `bpf_iter_css_next()`, and `bpf_iter_css_destroy()` expose an opaque iterator object over `struct cgroup_subsys_state *`; supported flags mirror the main iterator except `SELF_ONLY` is absent from the kfunc constructor.
- Risks/study notes: only one read session is supported; if iteration spans multiple sessions after dropping `cgroup_mutex`, later reads fail with `-EOPNOTSUPP`; dead cgroups are skipped in `__cgroup_iter_seq_show()`; iterator programs may receive `NULL` cgroup during stop-time post-processing.
