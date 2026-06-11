# Research: sources/bpf-next/drivers/misc/keba/Makefile

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/keba/Makefile`
- Purpose: build wiring for KEBA misc drivers.
- Important symbols/configuration:
  - `obj-$(CONFIG_KEBA_CP500) += cp500.o`
  - `obj-$(CONFIG_KEBA_LAN9252) += lan9252.o`
- Dependencies/integration:
  - Straight mapping from Kconfig symbols to object files.
- Risks:
  - None in logic; only build selection.
- Study notes:
  - Confirms the KEBA support is split into two independently compiled modules.
