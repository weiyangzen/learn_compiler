# Research: sources/bpf-next/arch/powerpc/platforms/44x/idle.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/idle.c`
Purpose: fallback 44x idle implementation that enters wait state unless overridden by `idle=spin`.
Key symbols/config: `ppc44x_idle()`, `ppc44x_idle_init()`, early param `idle_param()`, global `mode_spin`.
Dependencies/integration: installs `ppc_md.power_save` at `arch_initcall` unless CPM or boot parameters replace it.
Risks/study notes: very small but architecture-critical; CPM build disables this object entirely, and the boot-param path nulls `power_save` to force spin-idle.
