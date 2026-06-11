# Research: sources/bpf-next/drivers/net/ethernet/tundra/tsi108_eth.h

Source group: `group-002672-f05646bebfab`
Grouped report: `Docs/researches/groups/group-002672-f05646bebfab_research.md`

## `sources/bpf-next/drivers/net/ethernet/tundra/tsi108_eth.h`
- Purpose: register map and DMA descriptor ABI for the Tsi108 GigE controller; this is a pure hardware-definition header consumed by the actual driver.
- Important symbols: `TSI_WRITE/READ` and `TSI_WRITE_PHY/READ_PHY` wrap big-endian MMIO access; the file defines register offsets, bitfields for MAC/EC/statistics/interrupt blocks, and queue control fields for TX/RX engines.
- Descriptor ABI: `tx_desc` and `rx_desc` are explicitly `aligned(32)` and annotated as assuming big-endian byte order; ownership, SOF/EOF, checksum/padding/VLAN, and error bits live in `misc`/status fields.
- Dependencies/integration: only includes `<linux/types.h>` but assumes surrounding code provides `data->regs`, `data->phyregs`, `out_be32`, and `in_be32`; consumer code must honor the register layout exactly.
- Risks/study notes: endianness is the central hazard here; using little-endian descriptor writes or wrong alignment would break DMA. Statistics counters expose per-register carry bits and separate carry summary registers, so readers likely need rollover handling rather than naïve reads.
