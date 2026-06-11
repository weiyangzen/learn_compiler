# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_mbox.c

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_mbox.c`
Purpose: PF mailbox dispatcher for both VF-originated requests and AF-originated responses/upcalls. It also owns PF-side inline IPsec LF setup triggered by mailbox commands.

Important symbols/configuration: `forward_to_af()`, VF local handlers for `GET_CAPS`, `GET_ENG_GRP_NUM`, `GET_KVF_LIMITS`, inline-IPsec configuration path (`handle_msg_rx_inline_ipsec_lf_cfg`, `rx_inline_ipsec_lf_cfg`, `send_inline_ipsec_inbound_msg`), AF response processors, and mailbox IRQ/work handlers.

Dependencies: common CPT helpers, PF state header, RVU register macros, mailbox message formats, LF helpers.

Integration role: this file is the PF’s mailbox policy layer. It decides which VF requests are answered locally, which are forwarded to AF, how AF responses are routed back to VFs, and how inline-IPsec mailbox flows create/manage PF-owned LFs.

Risks: mailbox forwarding copies opaque payloads and depends on exact size math; `rsrc_req_blkaddr` selects whether AF responses update `lfs` or `cpt1_lfs`, so concurrent operations on both blocks would be sensitive; `handle_msg_cpt_inst_lmtst()` submits a raw instruction from AF without extra validation here.

Study notes: pair this with `otx2_cpt_mbox_common.c` to see request construction vs response consumption, and with `otx2_cptpf_main.c` for where workqueues and interrupts are wired.
