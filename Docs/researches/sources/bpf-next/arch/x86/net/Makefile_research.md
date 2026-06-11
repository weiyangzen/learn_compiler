# Research: sources/bpf-next/arch/x86/net/Makefile

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/net/Makefile`
Purpose: arch-specific build selection for x86 BPF JIT objects.

Important symbols/configuration:
- On `CONFIG_X86_32=y`: `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp32.o`
- Otherwise: `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp.o bpf_timed_may_goto.o`

Dependencies:
- Kbuild config symbols `CONFIG_X86_32` and `CONFIG_BPF_JIT`.

Integration role:
- Decides which x86 BPF JIT backend objects participate in the build.

Risks:
- `bpf_timed_may_goto.o` is only built on non-32-bit configurations per this file; any shared assumptions must respect that split.

Study notes:
- This is pure build plumbing; useful when tracing why a JIT object is or is not present in a given kernel configuration.
