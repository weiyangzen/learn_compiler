# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_auxr.h

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_auxr.h`
- Public header for the BNGE auxiliary/RDMA bridge, defining shared message/MSI-X/resource structures and exported registration APIs.
- Key symbols are `struct bnge_msix_info`, `struct bnge_fw_msg`, `struct bnge_auxr_info`, `struct bnge_auxr_dev`, capability flags `BNGE_ARDEV_*`, and the four auxiliary lifecycle functions plus `bnge_send_msg`.
- Depends on the auxiliary bus and on `struct bnge_dev` from `bnge.h`. Integration role is a contract between the L2 BNGE driver and any auxiliary consumer that binds to the `"rdma"` auxiliary device.
- Risks/study notes: `struct bnge_auxr_dev` exposes raw BAR and doorbell sizing information directly to consumers; `en_state` mirrors BNGE internal state bits, so consumers are coupled to BNGE state conventions.
