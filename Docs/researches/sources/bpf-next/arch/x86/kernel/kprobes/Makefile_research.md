# Research: sources/bpf-next/arch/x86/kernel/kprobes/Makefile

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/kprobes/Makefile`
- Purpose: build selection for x86 kprobes pieces.
- Key symbols/config: `core.o` under `CONFIG_KPROBES`, `opt.o` under `CONFIG_OPTPROBES`, `ftrace.o` under `CONFIG_KPROBES_ON_FTRACE`.
- Dependencies/integration: mirrors the runtime split visible in the source files: core INT3/singlestep path, optimized jump detours, and ftrace-based probes.
- Risks/study notes: feature availability is entirely config-driven; reading the source requires tracking which compilation units are present for a given kernel config.
