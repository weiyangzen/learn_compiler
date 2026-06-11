# Research: sources/bpf-next/kernel/bpf/preload/Makefile

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/preload/Makefile`
- Kernel build rules for the preload module.
- Important configuration: builds `bpf_preload.o` from `bpf_preload_kern.o` when `CONFIG_BPF_PRELOAD_UMD` is enabled, and adds `tools/lib` include path for libbpf-generated skeleton headers.
- Integration role: bridges normal kernel module build with generated libbpf skeleton artifacts.
