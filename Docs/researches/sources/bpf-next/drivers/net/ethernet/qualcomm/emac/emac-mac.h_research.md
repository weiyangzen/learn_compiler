# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-mac.h

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-mac.h`
- Purpose: descriptor/ring ABI and MAC-layer public interface for the EMAC driver.
- Important symbols: register offsets for EMAC wrapper CSR/timestamp registers, DMA-order enums, descriptor bitfield access macros `BITS_GET/BITS_SET`, hardware descriptor structs `emac_rrd` and `emac_tpd`, ring/container structs (`emac_ring_header`, `emac_buffer`, `emac_rfd_ring`, `emac_rrd_ring`, `emac_rx_queue`, `emac_tpd_ring`, `emac_tx_queue`), and exported MAC-layer function prototypes.
- Dependencies: expects Linux endian helpers and core networking types via including translation unit headers; the macros encode the hardware descriptor format in little-endian `u32` words.
- Integration role: shared contract between `emac-mac.c` and the rest of the EMAC driver. It defines the in-memory descriptor layout used for DMA with the device.
- Risks: descriptor field macros are the effective hardware ABI; changes here must stay aligned with silicon documentation. `TPD_BUFFER_ADDR_H_SET()` notes an assumption that timestamping is never enabled, so upper address bits are repurposed under that constraint.
- Study notes: `RRD_UPDT` is the ownership/valid bit for RX completion; many queue indices are software-maintained mirrors of mailbox/MMIO indices, making this header a good map of the ring state model.
