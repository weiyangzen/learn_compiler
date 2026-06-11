# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/defines.h

Source group: `group-002524-c82ee57f3ed2`
Grouped report: `Docs/researches/groups/group-002524-c82ee57f3ed2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/defines.h`
- Purpose: VF-local hardware constants and descriptor layouts for the `ixgbevf` driver.
- Important symbols/configuration: device IDs for 82599/X540/X550/X550EM/E610 VF variants; VF limits like `IXGBE_VF_MAX_TX_QUEUES`/`RX_QUEUES`; link-speed bits; queue/interrupt/register masks; advanced RX/TX descriptor status/error bit definitions; descriptor unions `ixgbe_adv_tx_desc` and `ixgbe_adv_rx_desc`; context descriptor struct `ixgbe_adv_tx_context_desc`; ITR/error-code constants.
- Dependencies: assumes common kernel integer/bit macros and is consumed by the VF driver sources for register programming and descriptor parsing.
- Integration role: this is the low-level ABI contract between driver code and the VF hardware/MMIO descriptor format.
- Risks: duplicated macro names appear (`IXGBE_RXDCTL_ENABLE`, `IXGBE_TXDCTL_ENABLE`) and must stay numerically consistent; any mismatch here directly corrupts RX/TX parsing or register programming; descriptor field endianness is explicit and easy to misuse.
- Study notes: keep this file open when reading RX/TX hot paths, ethtool register tests, and IPsec descriptor decoding.
