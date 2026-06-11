# Research: sources/bpf-next/drivers/net/phy/mscc/mscc_macsec.c

Source group: `group-002698-56595c8780e7`
Grouped report: `Docs/researches/groups/group-002698-56595c8780e7_research.md`

## `sources/bpf-next/drivers/net/phy/mscc/mscc_macsec.c`
- Purpose: implements MACsec offload for supported Microsemi VSC85xx PHYs. It programs the PHY’s MACsec ingress/egress engines, installs classification flows, loads transform records, and wires Linux `macsec_ops` callbacks into the PHY driver.
- Important symbols: `vsc8584_macsec_phy_read()` / `vsc8584_macsec_phy_write()` are the low-level banked register accessors; `__vsc8584_macsec_init()` performs one-time block/MAC/fc-buffer setup; `vsc8584_macsec_flow()` maps `struct macsec_flow` into SAM match/action registers; `vsc8584_macsec_transformation()` writes crypto context records; `vsc8584_handle_macsec_interrupt()` detects TX PN rollover and reports it with `macsec_pn_wrapped()`.
- Dependencies: Linux phylib page switching and MDIO access, `crypto/aes.h` for GHASH subkey derivation, `net/macsec.h` data structures and callbacks, plus register definitions from `mscc_macsec.h`, `mscc_mac.h`, and `mscc_fc_buffer.h`. It also depends on `struct vsc8531_private` fields managed in `mscc_main.c`.
- Integration role: called from `vsc8584_config_init()` via `vsc8584_macsec_init()`, then used at runtime by the net/macsec stack through `phydev->macsec_ops`. Interrupt enable is configured separately by `vsc8584_config_macsec_intr()`.
- Risks: heavy use of undocumented magic constants in init sequences; busy polling in `vsc8584_macsec_phy_{read,write}()` with no sleep and weak timeout/error reporting; `vsc8584_macsec_find_flow()` keys only on `(assoc_num, bank)`; transform programming casts raw key buffers to `u32 *`, so alignment/endianness assumptions are embedded in the hardware write path.
- Study notes: the file is structured in layers: raw register access -> block bring-up -> flow allocation/programming -> SecY/RXSC/RXSA/TXSA lifecycle -> interrupt handling. The default-flow setup for `ETH_P_PAE` is important because it explicitly bypasses MKA traffic around MACsec processing.
