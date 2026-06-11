# Research: sources/bpf-next/arch/x86/kernel/cpu/microcode/Makefile

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/microcode/Makefile`
- Purpose: build wiring for x86 microcode support.
- Important symbols/config: `core.o` is always part of `microcode-y`; `obj-$(CONFIG_MICROCODE)` builds `microcode.o`; vendor pieces are gated by `CONFIG_CPU_SUP_INTEL` and `CONFIG_CPU_SUP_AMD`.
- Integration role: expresses that microcode support is a composed object with shared core plus vendor-specific backends.
- Risks/study notes: only build topology is visible here; actual load/update policy and interfaces are outside this subset.
