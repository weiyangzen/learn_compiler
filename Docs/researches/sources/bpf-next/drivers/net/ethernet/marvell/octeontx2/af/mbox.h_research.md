# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mbox.h

Source group: `group-002533-0d77d91815c3`
Grouped report: `Docs/researches/groups/group-002533-0d77d91815c3_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mbox.h`
- Purpose: mailbox protocol definition header. It defines mailbox memory layout, transport structs, message IDs, and the request/response structs for AF/PF/VF control operations.
- Important symbols/config: `MBOX_SIZE`, region offsets/sizes, `MBOX_DIR_*`, `struct otx2_mbox`, `struct otx2_mbox_dev`, `struct mbox_hdr`, `struct mbox_msghdr`, the `MBOX_MESSAGES`/`MBOX_UP_*` ID tables, and the large family of payload structs. For CN20K specifically: `cn20k_mcam_entry`, `npc_cn20k_mcam_write_entry_req`, `npc_cn20k_mcam_alloc_and_write_entry_req`, `npc_cn20k_mcam_read_entry_rsp`, `npc_cn20k_get_kex_cfg_rsp`, `npa_cn20k_aq_enq_*`, and `nix_cn20k_aq_enq_*`.
- Dependencies: includes `common.h`, `cn20k/struct.h`, and `rvu_struct.h`; `mbox.c` implements the transport using these definitions, and `npc.c` implements several CN20K NPC handlers.
- Integration role: this is the AF/PF/VF ABI surface. The message list binds numeric IDs to specific structs and is the source of truth for what remote control operations exist.
- Risks: ID values and struct layouts are compatibility-sensitive. Several structs intentionally reserve space for forward expansion; callers must not assume padding is meaningless. `MKEX_NAME_LEN` is redefined within multiple response-struct blocks, which works but increases macro-scope fragility.
- Study notes: for this subset, the CN20K additions show the architectural delta clearly: wider MCAM entries, virtual-index aware allocation, CN20K AQ context types, defrag support, and profile/KEX introspection over mailbox.
