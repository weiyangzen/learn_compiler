# Research: sources/bpf-next/arch/s390/kernel/Makefile

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/Makefile`
- Build manifest for `arch/s390/kernel`: selects core objects, optional feature objects via `CONFIG_*`, and per-file compiler/sanitizer overrides.
- Important configuration knobs include `CONFIG_FUNCTION_TRACER`, `CONFIG_KPROBES`, `CONFIG_BPF_SYSCALL`, `CONFIG_KEXEC_*`, `CONFIG_PERF_EVENTS`, and `CONFIG_SYSFS`; tracing is disabled on sensitive objects, some sanitizers are disabled in early/ipl/kexec code, and sibling-call optimization is disabled for stack-walk code to preserve correct register-15 semantics.
