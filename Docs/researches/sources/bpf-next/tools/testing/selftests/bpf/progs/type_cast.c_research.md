# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/type_cast.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/type_cast.c`
Purpose: exercises kernel-context casting and CO-RE casts. Important symbols: task storage map `enter_id`, globals capturing device and skb fields, `md_xdp()` using `bpf_cast_to_kern_ctx()`, `md_skb()` using `bpf_core_cast()`, `untrusted_ptr()` casting `task_struct *`, and `kctx_u64()`. Dependencies/integration: depends on `vmlinux.h`, CO-RE field access, and kfunc declarations from `bpf_kfuncs.h`. Risks/study: this is about verifier trust and pointer typing, especially when converting generic BPF contexts into kernel internal structs.
