# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_mbx.c

Source group: `group-002484-54edfbd4f617`
Grouped report: `Docs/researches/groups/group-002484-54edfbd4f617_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_mbx.c`
- Purpose: mailbox transport/state-machine implementation for both PF<->VF and PF<->switch-manager channels, including FIFO management, header validation, CRC tracking, connect/disconnect sequencing, and handler dispatch.
- Important symbols/configuration: low-level FIFO helpers (`fm10k_fifo_*`) operate on DWORD-framed TLV messages; PF/VF mailbox flow uses `fm10k_mbx_process`, `fm10k_mbx_process_connect/data/disconnect/error`, CRC helpers, and error header generation; switch-manager flow uses parallel `fm10k_sm_mbx_*` helpers with a different header format and simpler version/error negotiation.
- Dependencies: relies on mailbox/header constants from `fm10k_mbx.h`, TLV parsing/handler tables via `fm10k_tlv_msg_parse` and `struct fm10k_msg_data`, plus register I/O helpers `fm10k_read_reg`/`fm10k_write_reg`.
- Integration role: this is the control-plane transport used by higher-level MAC/VLAN, lport, VF, and switch-manager operations; init entry points `fm10k_pfvf_mbx_init` and `fm10k_sm_mbx_init` populate `mbx->ops` for the rest of the driver.
- Risks and study notes: mailbox indices intentionally avoid raw `0`/all-ones offsets, so `*_head_add/sub` and `*_tail_add/sub` logic is subtle; CRC accumulation is incremental across in-flight data, not per-message; `fm10k_mbx_enqueue_tx` always returns `0` after internal retries even when it marks timeout/busy stats, so callers rely on side effects/state more than direct error propagation.
