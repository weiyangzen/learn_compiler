# Research: sources/bpf-next/arch/nios2/Kconfig.debug

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/Kconfig.debug`
- Purpose/integration: debug-specific Nios II option for early printk.
- Key symbols/deps: `EARLY_PRINTK` defaults `y`, depends on `TTY`, and selects `SERIAL_CORE_CONSOLE`.
- Study notes: boot/compressed console code uses separate pre-kernel console logic; this Kconfig controls early kernel console support.
