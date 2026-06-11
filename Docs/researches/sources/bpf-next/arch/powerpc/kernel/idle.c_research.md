# Research: sources/bpf-next/arch/powerpc/kernel/idle.c

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/idle.c`
Purpose: generic PowerPC idle wrapper in C, exposing `arch_cpu_idle()`, `cpuidle_disable`, and `powersave=off` parsing, while delegating platform-specific idle work to `ppc_md.power_save`. Important symbols/configuration are `cpuidle_disable`, `powersave_off()`, `arch_cpu_idle()`, `powersave_nap`, and the optional `powersave-nap` sysctl under `CONFIG_SYSCTL`; `CONFIG_PPC_970_NAP` adds `power4_idle()`. Dependencies/integration: runlatch control, IRQ state normalization, `prep_irq_for_idle()`, and machine callback wiring; risks are mostly semantic, especially that some platform idle callbacks return with IRQs enabled and the wrapper must normalize that.
