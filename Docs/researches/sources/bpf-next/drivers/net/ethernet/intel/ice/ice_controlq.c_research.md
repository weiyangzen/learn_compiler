# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_controlq.c

Source group: `group-002496-60876cb91553`
Grouped report: `Docs/researches/groups/group-002496-60876cb91553_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_controlq.c`
Purpose: implements the ICE control/admin/mailbox/sideband queue lifecycle and synchronous command/event path. It allocates DMA descriptor rings and per-entry buffers, programs queue MMIO registers, validates firmware API compatibility, sends AQ commands, and drains receive events.

- Important symbols: `ICE_CQ_INIT_REGS` wires queue register offsets/masks from `PF_FW/PF_MBX/PF_SB`; `ice_init_sq/rq`, `ice_shutdown_sq/rq`, `ice_init_all_ctrlq`, `ice_destroy_all_ctrlq`; `ice_sq_send_cmd` is the core synchronous transmit path; `ice_clean_rq_elem` is the ARQ consumer; `ice_aq_ver_check` enforces expected FW API windows.
- Dependencies: heavy on `rd32/wr32/rd32_poll_timeout/ice_flush`, `dmam_alloc_coherent`, `devm_kcalloc/kfree`, queue structs from `ice_controlq.h`, AQ descriptor definitions (`struct libie_aq_desc`, `LIBIE_AQ_FLAG_*`), and firmware helpers like `ice_aq_get_fw_ver`, `ice_aq_q_shutdown`.
- Integration role: foundational transport for most firmware interactions in the driver; DCB, DDP, and likely other subsystems build all AQ requests on top of `ice_sq_send_cmd` and receive async notifications via `ice_clean_rq_elem`.
- Risks: strict dependence on correct queue sizing/register masks; cleanup paths are macro-heavy and easy to audit incorrectly; `ice_sq_send_cmd` is synchronous and timeout-driven, so FW stalls surface as `-EIO`; command completion trusts head polling over DD bits; AQ version check allows some minor drift but blocks newer major FW.
- Study notes: follow the send path end-to-end (`ice_fill_dflt_direct_cmd_desc` -> `ice_sq_send_cmd` -> MMIO tail bump -> `ice_sq_done`), then the ARQ refill logic in `ice_clean_rq_elem`; note separate locks for SQ and RQ and that reset/critical FW errors short-circuit command handling.
