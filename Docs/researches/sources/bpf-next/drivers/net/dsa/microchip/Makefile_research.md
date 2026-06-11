# Research: sources/bpf-next/drivers/net/dsa/microchip/Makefile

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/Makefile`
- Purpose: build wiring for the Microchip DSA switch family.
- Important symbols/config:
  - Aggregates `ksz_common.o`, `ksz_dcb.o`, `ksz9477*`, `ksz8.o`, `lan937x_main.o` into `ksz_switch.o`.
  - Adds `ksz_ptp.o` only when `CONFIG_NET_DSA_MICROCHIP_KSZ_PTP` is enabled.
  - Transport modules: `ksz9477_i2c.o`, `ksz_spi.o`, `ksz8863_smi.o`.
- Dependencies/integration:
  - Shows that `ksz8.c` is one family implementation inside a larger common switch module.
- Risks:
  - None beyond understanding symbol provenance.
- Study notes:
  - Useful for locating which family-specific source participates in the monolithic `ksz_switch` object.
