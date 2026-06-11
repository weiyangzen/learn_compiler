# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_els.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_els.h`
Purpose: declarations for ELS/CT/BLS IO objects and all send helpers.

Important symbols/configuration: `EFC_ELS_IO_POOL_SZ`, `EFC_STATUS_INVALID`, `struct efc_els_io_req`, callback typedef `efc_hw_srrs_cb_t`, and the large exported surface for request/response builders.

Dependencies/integration: included through `efc.h` and backed by `efc_els.c`.

Risks/study notes: several declarations in this header are not implemented in the visible subset (`efc_send_prlo`, `efc_send_pdisc`, `efc_send_flogi_acc`, `efc_bls_send_acc_hdr`, `efc_bls_send_rjt_hdr`). That may be fine if defined elsewhere, but within this prompt it is an unresolved interface surface.
