# Research: sources/bpf-next/arch/x86/ia32/Makefile

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/ia32/Makefile`
- Purpose: build fragment for IA32 emulation audit support.
- Important symbols/config: `audit.o` is included only when both `CONFIG_IA32_EMULATION` and `CONFIG_AUDIT` are enabled.
- Dependencies/integration: tiny config bridge between x86 compat emulation and audit subsystem.
- Risks/study notes: no extra logic; behavior is entirely configuration-driven.
