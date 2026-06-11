# Research: sources/bpf-next/arch/s390/kernel/bpf.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/bpf.c`
- Minimal BPF kfunc export file that exposes `bpf_get_lowcore()` to BPF programs and returns the current CPU lowcore.
- Depends on `<asm/lowcore.h>` and BTF/kfunc macros; integration role is letting verified BPF code access s390 lowcore state. Study note: this is a narrow architecture hook, but the returned pointer targets very architecture-specific per-CPU state.
