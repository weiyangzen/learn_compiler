# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_mbox.c

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_mbox.c`
Purpose: VF mailbox receive/transmit path plus bounce-buffer handling. It synchronizes mailbox memory into a VF-private buffer, decodes PF responses, and exposes small helper functions to request engine-group numbers, kvf limits, and capabilities.

Important symbols/configuration: `otx2_cpt_mbox_bbuf_init()`, `otx2_cpt_sync_mbox_bbuf()`, mailbox IRQ/work handler pair, response parser `process_pfvf_mbox_mbox_msg()`, and send helpers `otx2_cptvf_send_eng_grp_num_msg()`, `otx2_cptvf_send_kvf_limits_msg()`, `otx2_cptvf_send_caps_msg()`.

Dependencies: common CPT/mailbox helpers and RVU register macros.

Integration role: this is the VF control-plane transport endpoint. `otx2_cptvf_main.c` and request/LF init code rely on the parsed mailbox side effects here to populate `vf_id`, engine-group IDs, kvf limits, MSI-X offsets, and capability arrays.

Risks: bounce-buffer mode rewires `mdev->mbase`, so mailbox code must consistently use `hwbase` when copying from hardware; response parsing silently ignores some message types and treats unsupported ones as errors only in logs.

Study notes: compare the local state updates here with the send helpers and with PF-side response generation in `otx2_cptpf_mbox.c`.
