# Research: sources/bpf-next/arch/x86/kernel/acpi/madt_playdead.S

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/acpi/madt_playdead.S`
- Purpose: minimal assembly trampoline that hands a CPU to BIOS/firmware using the ACPI MADT multiprocessor wakeup reset vector.
- Important symbols/config: `asm_acpi_mp_play_dead`; inputs are `rdi` = reset vector and `rsi` = identity-map PGD.
- Dependencies: CR4/CR3 manipulation, identity-mapped page tables prepared in C, reset vector supplied by MADT wakeup parsing.
- Integration role: final low-level step used by ACPI MP offlining/play-dead code in `madt_wakeup.c`.
- Risks: assumes the trampoline itself is reachable before and after CR3 switch; disabling `CR4.PGE` and jumping through firmware vector is unforgiving if mappings are wrong.
- Study notes: the sequence is intentionally tiny: clear global pages, load identity CR3, jump to reset vector.
