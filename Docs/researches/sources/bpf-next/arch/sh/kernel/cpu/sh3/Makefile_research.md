# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/Makefile

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/Makefile`
- Build manifest for SH-3 CPU support. It selects common entry/probe/setup objects, conditionally adds subtype setup/serial helpers, per-subtype clock backends, and SH7720 pinmux when `CONFIG_GPIOLIB` is enabled.
- Study point: the file encodes architecture composition rules, especially that `clock-y` is subtype-selected and `serial-sh770x.o`/`serial-sh7710.o`/`serial-sh7720.o` are paired with matching setup objects.
