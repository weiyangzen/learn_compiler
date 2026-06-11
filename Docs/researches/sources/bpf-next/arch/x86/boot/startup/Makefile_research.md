# Research: sources/bpf-next/arch/x86/boot/startup/Makefile

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/startup/Makefile`
Build rules for position-independent x86 startup objects, explicitly disabling exports, ftrace/LTO/sanitizers/stack protector, enabling per-object `objtool --noabs`, and prefixing startup object symbols with `__pi_` via `objcopy`. The big integration idea is confinement: startup code must only call other startup code unless a symbol is deliberately re-exported.
