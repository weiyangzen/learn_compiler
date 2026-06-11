# Research: sources/bpf-next/kernel/bpf/preload/Kconfig

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/preload/Kconfig`
- Build-time gate for BPF preload support that pins embedded introspection programs into bpffs.
- Key config: `BPF_PRELOAD` depends on `BPF`, `BPF_SYSCALL`, and `!COMPILE_TEST`; `BPF_PRELOAD_UMD` builds the module, defaulting to `m`.
- Study note: the `!COMPILE_TEST` dependency intentionally keeps this out of broad “all*config” builds.
