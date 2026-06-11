# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/cmd_v1.c

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/cmd_v1.c`
- Purpose: builds HCI v1.0/v1.1 command descriptors and implements v1-style DAA.
- Important symbols: descriptor field macros for Address Assignment / Immediate / Regular / Combo / Internal Control commands; `enum hci_cmd_mode`; `mipi_i3c_hci_cmd_v1`.
- Core logic: `hci_cmd_v1_prep_ccc()`, `hci_cmd_v1_prep_i3c_xfer()`, and `hci_cmd_v1_prep_i2c_xfer()` choose immediate descriptors for short writes (`<=4` bytes) and regular descriptors otherwise; `fill_data_bytes()` inlines payload bytes into descriptor word 1 and nulls `xfer->data`.
- Dependencies/integration: depends heavily on DAT v1 (`mipi_i3c_hci_dat_v1`) because v1 commands address devices by DAT index, not wire address; DAA also reads DCT entry 0 through `i3c_hci_dct_get_val()`.
- DAA path: `hci_cmd_v1_daa()` allocates a temporary DAT slot, assigns one address at a time with ENTDAA, reads back PID/BCR/DCR from DCT, frees the temporary slot, then registers the device through the I3C core.
- Risks/study notes: comments admit the DAA flow is simplistic and temporary-entry based; broadcast/raw CCCs are rejected with `WARN_ON(raw)`; bus-rate-to-mode mapping is hard-coded thresholds rather than discovered from capabilities.
