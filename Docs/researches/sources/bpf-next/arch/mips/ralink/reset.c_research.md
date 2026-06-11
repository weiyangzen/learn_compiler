# Research: sources/bpf-next/arch/mips/ralink/reset.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/ralink/reset.c`
- Purpose: installs the machine restart path for Ralink systems by driving the system reset register.
- Key symbols: `SYSC_REG_RESET_CTRL`, `RSTCTL_RESET_PCI`, `RSTCTL_RESET_SYSTEM`, `ralink_restart()`, `mips_reboot_setup()`.
- Dependencies/integration: uses `rt_sysc_m32()` / `rt_sysc_w32()` from the Ralink register helpers and assigns `_machine_restart` at `arch_initcall` time.
- Risks/study notes: restart behavior is board-global and unconditional once installed. PCI reset is conditional on `CONFIG_PCI`; the code disables local IRQs and assumes the write to reset control never returns.
