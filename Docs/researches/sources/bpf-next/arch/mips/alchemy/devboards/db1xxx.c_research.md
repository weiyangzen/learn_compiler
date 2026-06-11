# Research: sources/bpf-next/arch/mips/alchemy/devboards/db1xxx.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/devboards/db1xxx.c`
Purpose: top-level dispatcher that selects the correct DB/PB board support based on CPU type and CPLD board ID.

Important symbols/configuration: `board_type_str()` maps `BCSR_WHOAMI` IDs to human-readable names; `board_setup()` selects one of `db1000_board_setup()`, `db1200_board_setup()`, `db1300_board_setup()`, `db1550_board_setup()` by CPU type and panics on failure; `db1xxx_arch_init()` registers PCI host devices for PCI-capable boards; `db1xxx_dev_init()` sets the machine name and calls the matching board device-setup function.

Dependencies: BCSR access, Alchemy CPU-type detection, and all board-specific setup functions.

Integration role: this is the central bridge from architecture-generic Alchemy bring-up (`setup.c`) to the concrete devboard-specific platform layout.

Risks: depends on `bcsr_read()` being valid after `board_setup()`; any mis-detected board ID can route both PCI and later device registration incorrectly.

Study notes: read this first when tracing boot flow across the devboard subtree.
