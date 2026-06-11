# Research: sources/bpf-next/drivers/net/dsa/realtek/rtl8365mb.c

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/rtl8365mb.c`
- Purpose: DSA subdriver for Realtek RTL8365MB-family switches over SMI/MDIO, covering chip detection, reset/init “jam tables”, CPU tagging, external port phylink setup, IRQ demux, PHY indirect access, and MIB/statistics handling.
- Important symbols/configuration: dense register map/macros for chip ID/reset/IRQ/PHY indirect access/CPU control/MIBs; `rtl8365mb_chip_info` and `rtl8365mb_chip_infos[]` select supported silicon variants and external interface capabilities; `rtl8365mb_cpu`, `rtl8365mb_port`, `rtl8365mb` hold runtime state; `rtl8365mb_variant` binds DSA ops, Realtek ops, command bytes, and chip-private size.
- Dependencies: kernel regmap, irqdomain, phylink, DSA, OF properties (`tx-internal-delay-ps`, `rx-internal-delay-ps`, `interrupt-controller`, `mdio`), and Realtek common helpers from `realtek.h`, `realtek-smi.h`, `realtek-mdio.h`, `rtl83xx.h`.
- Integration role: registers both platform and MDIO front-ends; `rtl8365mb_setup()` resets and initializes the ASIC, configures CPU ports and isolation, sets default STP/learning, registers user MDIO via `rtl83xx_setup_user_mdio()`, and exposes DSA/phylink callbacks for stats, MTU, STP, VLAN-adjacent port isolation, and CPU tag protocol switching.
- Risks: only RGMII is implemented despite hardware macros for other modes; chip init relies on vendor-derived jam tables and a “magic register” access sequence; MIB reads require serialized register sequences and use delayed work because `get_stats64` is atomic; IRQ support only handles link-change and has no per-port masking in hardware; many limits/macros are family-generic but support is narrow.
- Study notes: focus on indirect PHY OCP access flow, external interface force-mode sequencing relative to phylink callbacks, and the distinction between synchronous ethtool MIB reads vs cached `stats64` polling.
