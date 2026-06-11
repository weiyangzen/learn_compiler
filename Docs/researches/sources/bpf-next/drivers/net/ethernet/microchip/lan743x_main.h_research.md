# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan743x_main.h

Source group: `group-002589-3bb7bf3e4667`
Grouped report: `Docs/researches/groups/group-002589-3bb7bf3e4667_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan743x_main.h`
- Purpose: Master hardware/interface header for the LAN743x driver. It defines device IDs, CSR offsets and bitfields, DMA descriptor formats, interrupt/vector flags, driver-private structs, queue sizing, and exported helper prototypes.
- Important symbols/config: `struct lan743x_adapter` is the core object tying together PCI, phylink, PTP, GPIO, queues, and variant flags; `struct lan743x_tx`/`struct lan743x_rx` plus descriptor structs define the ring ABI; huge register/mask sets cover MAC, RFE, SGMII, PTP, DMA, OTP/EEPROM, and stats; compile-time constants like `LAN743X_USED_RX_CHANNELS`, `PCI11X1X_USED_TX_CHANNELS`, `LAN743X_TX_RING_SIZE`, and `LAN743X_MAX_FRAME_SIZE` shape runtime behavior.
- Dependencies: Includes phylink/PHY/PTP headers and expects implementation across multiple C files. Inline-like macros encode much of the driver’s hardware protocol.
- Integration role: This header is the shared vocabulary for the entire LAN743x subsystem. It exposes the effective hardware ABI to all implementation files, especially descriptor layouts and register semantics.
- Risks: Any macro error here propagates everywhere. Several structures and flags have implicit invariants that the C code depends on, such as descriptor spacing/alignment, queue counts, interrupt flag meanings, and variant maximums. Users of `adapter->flags` must avoid clobbering unrelated bits because the same field carries multiple meanings.
- Study notes: Focus first on `struct lan743x_adapter`, TX/RX descriptor bits, interrupt flag meanings, and the register families actually used in `lan743x_main.c`/`lan743x_ethtool.c`. The header is broad; not every defined register is exercised in the visible code.
