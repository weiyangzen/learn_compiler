# Research: sources/bpf-next/drivers/staging/Kconfig

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/Kconfig`
Top-level `STAGING` menu describing the support/quality contract for staging drivers and sourcing sub-Kconfig files such as `axis-fifo` and `fbtft`. Integration role is purely build-time configuration routing. Risk is organizational rather than code-level: only drivers listed here become user-selectable under `CONFIG_STAGING`.
