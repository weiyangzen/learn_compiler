# Research: sources/bpf-next/drivers/net/ethernet/ti/netcp_sgmii.c

Source group: `group-002670-2f57ea5d4b16`
Grouped report: `Docs/researches/groups/group-002670-2f57ea5d4b16_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/netcp_sgmii.c`
- Purpose: small SGMII control helper for reset, runtime reset, link-read, and mode programming.
- Important symbols: port-to-register mapping macros (`SGMII_OFFSET`, `SGMII_*_REG`), low-level accessors, and exported helpers `netcp_sgmii_reset`, `netcp_sgmii_rtreset`, `netcp_sgmii_get_port_link`, `netcp_sgmii_config`.
- Dependencies/config: depends on `netcp.h` for link-interface constants such as `SGMII_LINK_MAC_PHY` and on MMIO primitives. Callers in `netcp_ethss.c` pass the correct per-port SGMII base.
- Integration role: abstracts the SGMII block so the main ETHSS driver can configure ports without duplicating register programming logic.
- Risks: `netcp_sgmii_reset()` busy-waits forever with no timeout; `netcp_sgmii_config()` logs PLL/link failures but still returns `0`; configuration values are magic constants tied to undocumented hardware modes.
- Study notes: the key thing to verify against hardware docs is how interface enum values map onto `mr_adv_ability` and `control`, and why ports 2/3 use a separate offset formula.
