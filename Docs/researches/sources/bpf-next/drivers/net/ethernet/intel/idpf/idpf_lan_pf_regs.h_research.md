# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lan_pf_regs.h

Source group: `group-002510-8e70944d26b0`
Grouped report: `Docs/researches/groups/group-002510-8e70944d26b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lan_pf_regs.h`
- Purpose: PF-side register map and bitfield constants for queue tails, mailbox/admin queues, timesync, interrupts, function identity, and reset control.
- Important symbols: `PF_QRX_*`, `PF_QTX_*`, `PF_FW_*` mailbox registers, `PF_GLINT_*` interrupt/ITR macros, `PF_INT_DIR_OICR*` direct interrupt causes, and `PFGEN_*` reset/status controls.
- Dependencies/integration: consumed by PF register-init code through `reg_ops`; paired with `readl`/`writel` helpers and mailbox/PTP/interrupt setup paths elsewhere.
- Risks/study notes: this is ABI-level hardware metadata, so bit masks and offsets must match silicon/firmware exactly; helpers such as `PF_GLINT_ITR_ADDR` and `PF_GLINT_ITR()` encode spacing assumptions that callers must honor.
