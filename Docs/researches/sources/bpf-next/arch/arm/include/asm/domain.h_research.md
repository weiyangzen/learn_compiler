# Research: sources/bpf-next/arch/arm/include/asm/domain.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/domain.h`
Purpose: ARM domain-access control definitions and helpers. Important symbols are domain numbers/types, `DACR_*` presets, `get_domain()`/`set_domain()`, and `TUSER()`/`TUSERCOND()` macros that choose user-mode load/store encodings depending on `CONFIG_CPU_USE_DOMAINS`. Depends on thread info, barriers, and CP15 MMU presence; it integrates with PAN-like user access control and old ARM domain-based protection. Risks/study: domain numbering changes with `CONFIG_IO_36`, and `TUSER` generation is subtle because it affects faulting/user-access asm sequences.
