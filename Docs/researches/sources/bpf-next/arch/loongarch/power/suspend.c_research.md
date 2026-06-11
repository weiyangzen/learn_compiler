# Research: sources/bpf-next/arch/loongarch/power/suspend.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/power/suspend.c`
- Purpose: common suspend/resume state save/restore around Loongson platform sleep entry.
- Important symbols: `loongarch_common_suspend()`, `loongarch_common_resume()`, and `loongarch_acpi_suspend()`.
- Dependencies/integration: saves/restores page-table roots, page-walker controls, exception entry CSRs, EUEN/ECFG, per-CPU base, and time counter state; calls platform wake enable helpers and `loongarch_suspend_enter()`.
- Risks: resume must restore trap entrypoints and flush TLBs before reusing prior page tables; missing any CSR here would break post-resume execution in ways that look like random faults.
- Study notes: pairs directly with `suspend_asm.S`; C code handles control registers, asm handles full register/context transition.
