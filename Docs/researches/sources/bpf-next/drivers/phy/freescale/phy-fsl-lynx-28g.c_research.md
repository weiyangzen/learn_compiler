# Research: sources/bpf-next/drivers/phy/freescale/phy-fsl-lynx-28g.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-lynx-28g.c`
- Purpose: Layerscape Lynx 28G multi-lane Ethernet SERDES PHY driver. It reads existing PLL/lane wiring, exposes per-lane PHYs, supports mode switching among SGMII/1000BASE-X, 10GBase-R, and USXGMII, and periodically repairs CDR lock loss.
- Important symbols/configuration: `struct lynx_28g_priv`, `struct lynx_28g_pll`, `struct lynx_28g_lane`, `lynx_28g_proto_conf[]`, `lynx_28g_set_mode()`, `lynx_28g_validate()`, `lynx_28g_pll_read_configuration()`, `lynx_28g_cdr_lock_check()`. PCCR/PCVT helpers manage protocol-converter side effects.
- Dependencies/integration: Uses generic PHY with Ethernet `set_mode`/`validate`, OF child lanes or a flat 8-lane fallback, direct MMIO access, and delayed work on `system_power_efficient_wq`. Integration is tightly coupled to existing boot firmware lane/PLL setup.
- Risks/study notes: Busy-wait loops for lane reset/halt completion have no timeout. Only some lane modes are supported even though register definitions cover more protocols. The driver mutates shared protocol converter registers under a spinlock; mixed consumers on the same SoC would be fragile.
