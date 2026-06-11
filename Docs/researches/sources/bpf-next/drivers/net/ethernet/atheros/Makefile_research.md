# Research: sources/bpf-next/drivers/net/ethernet/atheros/Makefile

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/Makefile`
- Purpose: build dispatch for Atheros Ethernet drivers.
- Important symbols: object/subdirectory mappings for `ag71xx`, `atlx/`, `atl1e/`, `atl1c/`, and `alx/`.
- Integration role: ties the Kconfig options to either a single object (`ag71xx.o`) or family subdirectories.
- Study notes: `ATL1` and `ATL2` both reuse the `atlx/` directory, while `ALX` is separated as a modern standalone driver.
