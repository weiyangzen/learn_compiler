# Research: sources/bpf-next/drivers/net/mdio/mdio-cavium.h

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-cavium.h`
Purpose: Shared register/bitfield definitions and MMIO access wrappers for Cavium MDIO drivers.

Important symbols/config: `enum cavium_mdiobus_mode`, register offsets `SMI_CMD/WR_DAT/RD_DAT/CLK/EN`, unions `cvmx_smix_*`, and `struct cavium_mdiobus`. The `OCT_MDIO_BITFIELD_FIELD` macro handles host endianness layout for union bitfields.

Dependencies/integration: Abstracts `writeq/readq` vs Octeon-specific CSR accessors depending on `CONFIG_CAVIUM_OCTEON_SOC`; provides prototypes for the shared transaction functions.

Risks/study notes: This header is ABI-relevant for in-driver register layout. The bitfield-union approach is compact but fragile if register docs or compiler packing assumptions change.
