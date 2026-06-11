# Research: sources/bpf-next/drivers/soc/renesas/r9a08g045-sysc.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/renesas/r9a08g045-sysc.c`
Purpose: SoC-specific register-access policy and ID metadata for the RZ/G3S system controller.

Important symbols/configuration: Defines readable/writeable register whitelists for XSPI, GETH, PCIe, I2C/I3C, USB power-ready, and PCIe reset registers. `rzg3s_sysc_soc_id_init_data` sets family, expected ID `0x85e0447`, device-ID offset `0xa04`, and masks.

Dependencies/integration: Exported `rzg3s_sysc_init_data` is consumed by the generic `rz-sysc.c` driver to build a regmap/syscon and register SoC identity.

Risks/study notes: Access control is explicit-switch based; missing a register here means regmap clients cannot legally touch it even if hardware supports it.
