# Research: sources/bpf-next/drivers/net/phy/nxp-c45-tja11xx-macsec.c

Source group: `group-002699-66196256ba9e`
Grouped report: `Docs/researches/groups/group-002699-66196256ba9e_research.md`

## `sources/bpf-next/drivers/net/phy/nxp-c45-tja11xx-macsec.c`
- Purpose: MACsec offload implementation for NXP Clause 45 TJA11xx PHYs, exposing `macsec_ops` over vendor registers.
- Important symbols/config:
  - `struct nxp_c45_macsec` owns global SecY and TX SC bitmaps.
  - `struct nxp_c45_secy` tracks one offloaded SecY plus optional RX SC and SA list.
  - `struct nxp_c45_sa` models one TX/RX SA, selecting register bank A/B via `nxp_c45_sa_regs_get()`.
  - Register layout is memory-mapped through `VEND1_MACSEC_BASE`; helpers read/write 32-bit values using two 16-bit MMD transactions.
- Dependencies:
  - Depends on `net/macsec.h`, `net/dst_metadata.h`, and the enclosing PHY private struct from `nxp-c45-tja11xx.h`.
  - Runtime integration is through `phydev->macsec_ops` and interrupt cooperation with the main PHY driver.
- Integration role:
  - `nxp_c45_macsec_config_init()` enables MACsec/adapter blocks, adapter tag insertion, PN wrap threshold, and MKA EtherType filter.
  - `nxp_c45_mdo_*` methods implement the full MACsec lifecycle: SecY add/update/delete, RXSC/RXSA/TXSA management, stats retrieval, and TX tag insertion.
  - `nxp_c45_handle_macsec_interrupt()` processes PN-wrap interrupts per TX SC and calls `macsec_pn_wrapped()`.
- Risks:
  - State is maintained in linked lists plus bitmaps with no explicit lock in this file; correctness relies on MACsec/phylib call serialization.
  - `nxp_c45_mdo_dev_open()` enables MACsec via `nxp_c45_macsec_en(..., true)`, but the helper sets `MACSEC_CFG_BYPASS`; the naming vs bit semantics should be read carefully when debugging data-path state.
  - Several helpers ignore `nxp_c45_macsec_read/write()` return values in void functions, so transient MDIO failures can silently skew software/hardware state.
- Study notes:
  - Start with `nxp_c45_mdo_add_secy()`, `nxp_c45_mdo_add_txsa()`, `nxp_c45_mdo_add_rxsa()`, and `nxp_c45_handle_macsec_interrupt()`; these define the resource model.
  - The driver supports up to `TX_SC_MAX == 4` offloaded SecYs/TX SCs.
