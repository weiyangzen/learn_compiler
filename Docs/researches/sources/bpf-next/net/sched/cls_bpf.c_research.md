# Research: sources/bpf-next/net/sched/cls_bpf.c

Source group: `group-004130-8647ce0660a7`
Grouped report: `Docs/researches/groups/group-004130-8647ce0660a7_research.md`

## `sources/bpf-next/net/sched/cls_bpf.c`
- Purpose: TC classifier backed by classic BPF bytecode or eBPF programs, with optional direct-action mode and explicit hardware offload support.
- Important symbols: `cls_bpf_prog` holds program object, result, generic tc flags, offload counters, tc actions, handle, and source metadata; runtime path is `cls_bpf_classify()`; program loaders are `cls_bpf_prog_from_ops()` and `cls_bpf_prog_from_efd()`; hardware integration flows through `cls_bpf_offload[_cmd]()` and `cls_bpf_reoffload()`.
- Configuration/ABI details: supported generic flags are only `TCA_CLS_FLAGS_SKIP_HW` and `TCA_CLS_FLAGS_SKIP_SW`; direct-action uses `TCA_BPF_FLAG_ACT_DIRECT`; eBPF programs must be `BPF_PROG_TYPE_SCHED_CLS`; dump exports eBPF ID/tag or classic sock_filter ops.
- Dependencies: depends on BPF core (`bpf_prog_get_type_dev`, `bpf_prog_run_data_pointers`, `bpf_prog_create`), tc action helpers, tc offload callback ABI (`TC_SETUP_CLSBPF`), and cls_api lifecycle/offload counters.
- Integration role: classifier kind `"bpf"` bridging TC to BPF and hardware drivers. It is one of the richer `tcf_proto_ops` users because it supports replace/add/destroy/reoffload and updates per-filter in-hardware state.
- Risks: semantics differ sharply between direct-action and action-list mode; ingress path temporarily pushes/pulls MAC header around BPF execution; skip-sw requires successful hardware placement or change fails; offload rollback logic is nontrivial and can recurse to restore old state.
- Study notes: read `cls_bpf_classify()` together with `cls_bpf_change()` and `cls_bpf_offload_cmd()`; those three explain runtime behavior, userspace flags, and driver ABI. This file is a good example of how classifier-private flags synchronize with generic `cls_api` offload accounting.
