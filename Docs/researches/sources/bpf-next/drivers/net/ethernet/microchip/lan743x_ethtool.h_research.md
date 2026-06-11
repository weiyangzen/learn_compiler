# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan743x_ethtool.h

Source group: `group-002589-3bb7bf3e4667`
Grouped report: `Docs/researches/groups/group-002589-3bb7bf3e4667_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan743x_ethtool.h`
- Purpose: Shared ethtool-facing definitions for LAN743x register dump indexing and ops export.
- Important symbols/config: `LAN743X_ETH_REG_VERSION`, enum indices for common CSR dump slots (`ETH_*`) and SGMII register dump slots (`ETH_SR_*`, `ETH_VR_*`), and `extern const struct ethtool_ops lan743x_ethtool_ops`.
- Dependencies: Includes Linux ethtool types and is consumed by both main driver code and ethtool implementation.
- Integration role: Defines the stable order/meaning of register dump entries returned by `get_regs()`, especially the split between common CSRs and optional SGMII MMD registers.
- Risks: Enum ordering is part of the effective userspace dump ABI for this driver version; insertions must preserve expectations or bump the version.
- Study notes: Read alongside `lan743x_common_regs()` and `lan743x_sgmii_regs()` to map enum slots to actual hardware reads.
