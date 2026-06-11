# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_mbox_common.c

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_mbox_common.c`
Purpose: shared mailbox helpers for CPT PF/VF code. It builds mailbox requests, sends them synchronously, and translates common errors into Linux errno returns.

Important symbols/configuration: `otx2_cpt_send_mbox_msg()`, `otx2_cpt_send_ready_msg()`, AF register helpers (`otx2_cpt_add_write_af_reg`, `otx2_cpt_read_af_reg`, `otx2_cpt_write_af_reg`), resource attach/detach, MSI-X offset query, LF reset, and LMTST table setup.

Dependencies: `otx2_cpt_common.h`, `otx2_cptlf.h`, mailbox core APIs like `otx2_mbox_alloc_msg_rsp`, `otx2_mbox_msg_send`, `otx2_mbox_wait_for_rsp`, and message structs/enums from included headers.

Integration role: this is the control-plane transport used by both PF and VF logic to talk to the AF and to initialize logical functions before datapath traffic begins.

Risks: many helpers assume response-side state is updated asynchronously elsewhere (`are_lfs_attached`, `msix_offset` arrays); `otx2_cpt_send_mbox_msg()` collapses all non-timeout errors to `-EFAULT`, which loses detail; mailbox access serialization is left to callers.

Study notes: follow how `pcifunc`, `blkaddr`, and output pointers like `ret_val` are threaded through requests, then compare with mailbox response handlers in PF/VF mailbox files.
