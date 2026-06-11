# Research: sources/bpf-next/drivers/net/phy/mscc/mscc_macsec.h

Source group: `group-002698-56595c8780e7`
Grouped report: `Docs/researches/groups/group-002698-56595c8780e7_research.md`

## `sources/bpf-next/drivers/net/phy/mscc/mscc_macsec.h`
- Purpose: defines the MACsec register map, bitfields, bank IDs, flow enums, and the in-memory `struct macsec_flow` used by `mscc_macsec.c`.
- Important symbols: `enum macsec_bank` selects hardware blocks (`MACSEC_INGR`, `MACSEC_EGR`, `HOST_MAC`, `LINE_MAC`, `FC_BUFFER`, `PROC_*`); `struct macsec_flow` stores match state, SA pointers, priority, port, and action bits; `CONTROL_*` macros describe transform-record control word encoding.
- Dependencies: includes `net/macsec.h` because flow objects directly store `struct macsec_rx_sa` / `struct macsec_tx_sa` pointers. The rest of the header is hardware-description-only.
- Integration role: shared contract between MACsec implementation and the rest of the mscc PHY driver; effectively the ABI for programming the VSC85xx MACsec engine.
- Risks: several macros are bank-context-sensitive rather than globally unique, e.g. bit 16 in `MSCC_MS_SAM_FLOW_CTRL_*` is `PROTECT_FRAME` on egress and `REPLAY_PROTECT` on ingress; odd spellings like `CTRYPTO_ALG_*` and `AUTH_ALG_AES_GHAS` are easy grep traps but appear intentional in this codebase.
- Study notes: most register address macros are formula-based (`MSCC_MS_XFORM_REC(x, y)`, `MSCC_MS_SAM_*`), so understanding index layout is more important than memorizing addresses. This header is the quickest way to decode magic register writes in `mscc_macsec.c`.
