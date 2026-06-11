# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/wlan.h

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/wlan.h`
- Purpose: Shared wire-format and bitfield definitions for CARL9170 RX/TX descriptors and PHY/MAC flags.
- Important symbols: RX rate/error/modulation constants, TX MAC/PHY bit masks, `_carl9170_tx_superframe`, `ar9170_rx_head`, `ar9170_rx_phystatus`, `ar9170_rx_macstatus`, `ar9170_get_decrypt_type()`, `enum ar9170_txq`.
- Dependencies/config: Includes `fwcmd.h`; under `__CARL9170FW__` exposes firmware-side packed bitfield structs, otherwise driver-side packed raw layouts.
- Integration role: This is the binary contract between host driver and device firmware. `rx.c` and `tx.c` parse/fill these layouts directly and assert sizes with `BUILD_BUG_ON`.
- Risks: Packed structs, bitfield layouts, and endian-sensitive masks are ABI-critical. There appears to be a suspicious macro reference `AR9170_TX_PHY_BW_SHIFT` while nearby code uses `_S`; if real, consumers must rely on matching external definitions. Queue mapping comments document severe hardware limitations around QoS vs AMPDU.
- Study notes: The file separates “pretty” firmware-side structs from raw host-side `_...` structs. Descriptor sizes (`CARL9170_TX_SUPERDESC_LEN`, `AR9170_TX_HWDESC_LEN`) are hard-coded invariants.
