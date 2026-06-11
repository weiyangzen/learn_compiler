# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ptp.h

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ptp.h`
- Purpose: publishes the PTP ops table symbol.
- Important symbols: `extern const struct qed_eth_ptp_ops qed_ptp_ops_pass;`
- Dependencies: depends on `struct qed_eth_ptp_ops` being visible through other included headers at call sites.
- Integration role: tiny declaration header used by the Ethernet/PTP integration path.
- Risks: none in the visible file beyond its reliance on external type declarations.
- Study notes: this header exists mainly to avoid exposing the larger implementation file to unrelated code.
