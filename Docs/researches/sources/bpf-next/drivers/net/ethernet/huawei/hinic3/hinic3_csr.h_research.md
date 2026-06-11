# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_csr.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_csr.h`
Defines HINIC3 CSR address map and register-encoding helpers for config vs mgmt BAR regions. Key symbols are register flags (`HINIC3_CFG_REGS_FLAG`, `HINIC3_MGMT_REGS_FLAG`), function attribute/mailbox/EQ/MSI-X register offsets, and bitfield helpers for MSI clear/indirect writes. It is the low-level register contract consumed by `hwif`, EQ, mailbox, and hwdev code; risks are silent breakage if offsets, endianness assumptions, or indirect-index sequencing differ from hardware. Study note: track which registers are per-function direct vs “set index then access” indirect windows.
