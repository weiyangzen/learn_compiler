# Research: sources/bpf-next/arch/um/kernel/early_printk.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/early_printk.c`
- Purpose: early boot console registration.
- Important symbols: `early_console_write()`, `early_console_dev`, `setup_early_printk()`, `early_param("earlyprintk", ...)`.
- Dependencies/integration: routes output to `um_early_printk()`.
- Risks/study notes: only registers once if `early_console` is unset.
