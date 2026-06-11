# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_int.c

Source group: `group-002617-572ffa775b39`
Grouped report: `Docs/researches/groups/group-002617-572ffa775b39_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_int.c`
- Purpose: interrupt, attention, IGU, CAU, status-block, and doorbell-recovery implementation for the driver.
- Important symbols: status-block wrappers (`struct qed_pi_info`, `struct qed_sb_sp_info`, `struct qed_sb_attn_info`), attention descriptors (`struct aeu_invert_reg_bit`, `aeu_descs`), specific attention callbacks (`qed_mcp_attn_cb`, `qed_pswhst_attn_cb`, `qed_grc_attn_cb`, `qed_pglueb_rbc_attn_cb`, `qed_dorq_attn_cb`), DPC path `qed_int_sp_dpc`, status-block lifecycle (`qed_int_sb_init/setup/release`, `qed_int_alloc/free/setup`), IGU/CAU helpers (`qed_int_cau_conf_sb`, `qed_int_igu_enable`, `qed_int_igu_reset_cam`, `qed_int_igu_read_cam`), doorbell recovery (`qed_db_rec_handler`).
- Configuration/constants: attention groups/regs (`MAX_ATTN_GRPS`, `NUM_ATTN_REGS`), polling timings for cleanup and doorbell recovery, default CAU coalescing usecs, and many bitfield definitions mirroring hardware attention registers.
- Dependencies: direct GRC access through `qed_rd/qed_wr`; IGU/CAU/DORQ/MISC register maps from `qed_reg_addr.h`; debug attention parsing through `qed_dbg_*`; SR-IOV/VF helpers; slowpath IRQ registration and MCP event handling.
- Integration role: central runtime interrupt engine. It binds IRQ delivery to per-protocol callbacks, translates raw AEU bits into actionable diagnostics, maintains IGU SB ownership, and performs recovery for dropped/overflowed doorbells.
- Risks: attention handling is highly stateful (`known_attn`, parity masks, deassertion-only callbacks) and easy to misunderstand; many fatal paths mask future attentions permanently; `qed_dorq_attn_handler()` has explicit missed-attention recovery, implying races are expected; IGU CAM reset mutates hardware allocation state and is sensitive to PF/VF resource accounting.
- Study notes: read in layers: status-block/DPC path first, then attention assertion/deassertion logic, then IGU/CAU provisioning. The long `aeu_descs` tables encode most of the semantic mapping from raw hardware bits to driver behavior.
