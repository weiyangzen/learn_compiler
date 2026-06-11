# Research: sources/bpf-next/arch/mips/kernel/r4k_switch.S

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/r4k_switch.S`
Purpose: R4k-style low-level context switch routine `resume`.

Important symbols/configuration: Similar to R2300 version but uses `LONG_*`/`PTR_*` macros, `set_saved_sp`, and wider ISA-friendly helpers.

Dependencies/integration: Scheduler, `thread_info`, CP0 status management, stack canary refresh, saved kernel SP machinery.

Risks: Same ordering sensitivity as the R2300 version; macro-expanded width handling must remain consistent across 32/64-bit builds.

Study notes: This is the commoner switch path; compare with `r2300_switch.S` to see how the architecture layer abstracts register size and saved SP handling.
