# Research: sources/bpf-next/include/linux/pm.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/pm.h`
Purpose: central Linux power-management API and data model. Key symbols: `pm_message_t`, the very large `struct dev_pm_ops`, PM-op helper macros, PM event constants/messages, runtime PM enums, `dev_pm_info`, `dev_pm_domain`, many generic PM helpers, and compile-time stubs. Integration role is the core contract between device drivers, buses, PM domains, and the PM core for system sleep, hibernation, and runtime PM. Risks/study: this header is specification-heavy; understanding callback ordering/semantics and the config-gated helper macros is essential before touching any PM-enabled driver.
