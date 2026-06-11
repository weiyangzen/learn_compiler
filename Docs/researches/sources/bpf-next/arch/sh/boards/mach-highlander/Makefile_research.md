# Research: sources/bpf-next/arch/sh/boards/mach-highlander/Makefile

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-highlander/Makefile`
Purpose: build routing for Highlander board support. Important configuration: always links `setup.o`, then selects one IRQ implementation per board and conditionally builds `pinmux-r7785rp.o`; `psw.o` is excluded for `CONFIG_SH_R7785RP=y`. Integration role: maps Kconfig board choice directly to hardware-specific interrupt and push-switch support. Risks/study: `psw.o` behavior depends both on board variant and `CONFIG_PUSH_SWITCH`.
