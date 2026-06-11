# Research: sources/bpf-next/arch/mips/sgi-ip30/ip30-power.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-power.c`
- Purpose: restart-hook installation for IP30.
- Key symbols: `ip30_machine_restart()`, `ip30_reboot_setup()`.
- Dependencies/integration: writes `HM_COLD_RST` into `heart_regs->mode` and installs `_machine_restart` at `subsys_initcall` time.
- Risks/study notes: this file only covers restart, not halt/poweroff. Several included headers are unused in the visible code, suggesting it may once have been broader.
