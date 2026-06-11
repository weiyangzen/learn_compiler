# Research: sources/bpf-next/arch/mips/kernel/idle.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/idle.c`
Purpose: chooses and exposes the CPU idle `wait` implementation for many MIPS CPU families.

Key symbols/configuration: exported function pointer `cpu_wait`, implementations `r3081_wait`, `r4k_wait_irqoff`, `rm7k_wait_irqoff`, `au1k_wait`, boot param `nowait`, selector `check_wait()`, and `arch_cpu_idle()`. `CONFIG_CPU_IDLE` adds `mips_cpuidle_wait_enter()`.

Dependencies/integration: relies on CPU type/feature detection (`current_cpu_type()`, `cpu_has_mips_r6`, `read_c0_config7()`), scheduler `need_resched()`, and the assembly `r4k_wait` symbol from exception code.

Risks/study notes: wait semantics differ by core and errata; this file encodes many CPU-specific safety exclusions. `r4k_wait_irqoff` is only safe where masked interrupts still unblock `wait`, explicitly called out for R6 and some Config7 cases.
