# Research: sources/bpf-next/arch/powerpc/platforms/8xx/cpm1.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/cpm1.c`
- Purpose/role: core CPM1 runtime support: reset, command submission, BRG programming, pinmux helpers, and optional GPIO-lib integration for CPM ports.
- Key symbols/deps: globals `cpmp` and `mpc8xx_immr`, `cpm_reset()`, `cpm_command()`, `cpm_setbrg()`, `cpm1_set_pin()`, `cpm1_clk_setup()`, optional `cpm1_gpiochip_add16()/add32()`.
- Risks/study notes: foundational file for 8xx boards and drivers; command issuing is spinlock-protected with polling timeout, and GPIO code relies on shadow copies of data registers for safe bit updates.
