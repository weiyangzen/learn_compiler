# Research: sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x_reg.h

Source group: `group-002378-1f63b9bfd4bc`
Grouped report: `Docs/researches/groups/group-002378-1f63b9bfd4bc_research.md`

## `sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x_reg.h`
- Purpose: register map header for XRS700x switch blocks; defines base addresses, per-port address formulas, and many bit/field constants.
- Important symbols: hierarchical base macros such as `XRS_PORT_BASE(x)`, `XRS_TS_BASE(x)`, and `XRS_SWITCH_CONF_BASE`; functional groups include device ID, GPIO, port state/VLAN/HSR/PTP/counters, RTC/timestamping, MAC table, and VLAN table via `XRS_VLAN(v)`.
- Dependencies: expects Linux bit helpers like `BIT()`. Consumers include the MDIO transport and likely the shared DSA switch logic in unseen files.
- Integration role: acts as the ABI contract between driver code and hardware layout; the MDIO regmap’s `max_register` is derived from `XRS_VLAN(VLAN_N_VID - 1)`.
- Risks/study notes: many counter macros are anchored at `XRS_PORT_CNT_BASE(0)` and assume software adds per-port context elsewhere; mistakes in using base-vs-absolute counter offsets would be easy. No type safety exists around 16-bit register spacing or port/index validity.
