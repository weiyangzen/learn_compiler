## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

Partial chunk of a large AMD DCN 3.1.4 ASIC register shift/mask header. This is source-level hardware metadata: C preprocessor `#define`s map named register fields to bit shifts and masks. No functions, structs, or executable logic are visible.

Purpose: provide bitfield constants for AMD display hardware register programming. The visible region covers display interrupt status chains, interrupt destination routing registers, DMCUB/RBBMIF control/status fields, and DMCUB memory-region address fields.

Important symbols/configuration:
- `DISP_INTERRUPT_STATUS_CONTINUE*`: chained display interrupt status registers from `CONTINUE` through `CONTINUE25`; bit 31 often links to the next continuation register.
- Interrupt sources include `OPTC`, `OTG`, `DIG`, `HPD`, `AUX`, `DPP`, `HUBP`, `HUBBUB`, `DCPG`, `DSC`, `DMCUB`, `ABM`, `AZ`, `WB`, `MPC`, `OPP`, `HPO`, and `DCIO`.
- `*_INTERRUPT_DEST`: per-block routing/destination masks for interrupt delivery, e.g. `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`.
- `DC_GPU_TIMER_START_POSITION_*`: packed 3-bit fields for VREADY, FLIP, V_UPDATE_NO_LOCK, and FLIP_AWAY start positions across display pipes.
- `RBBMIF_*`: timeout, status, interrupt, disable, and invalid-access flag fields for the RBBM interface.
- `DMCUB_REGION*`: low/high offset, top address, enable, and code-window region fields for DMCUB address mapping.
- `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, `DMCUB_INTERRUPT_STATUS`: DMCUB interrupt enable/ack/status bit definitions; the chunk ends mid-definition at `DMCUB_INTERRUPT_STATUS__DMCUB_INBOX0_READY_INT_STAT_MASK 0x00`, so this file view is incomplete.

Dependencies and integration role: this header depends only on the C preprocessor but is meaningful only with matching DCN 3.1.4 register address definitions and driver register access helpers. Consumers use each `__SHIFT` and `MASK` pair to extract or program fields in memory-mapped GPU registers. The naming indicates it is part of AMDGPU display/DC register plumbing rather than portable application logic.

Risks:
- Values are hardware ABI: wrong masks or shifts can misroute interrupts, miss status bits, corrupt DMCUB region configuration, or break display timing/HPD/AUX handling.
- The chunk contains generated-style spelling quirks such as `OCCURED` and `INTERRPUT`; callers must match these exact macro names.
- Continuation registers rely on bit-31 chaining; skipping a continuation mask can hide later interrupt sources.
- The chunk boundary truncates the last visible macro, so no conclusion should be drawn about the complete `DMCUB_INTERRUPT_STATUS` block from this excerpt alone.

Study notes: treat this as generated register-description data. Review by grouping fields by hardware block, verifying mask/shift consistency, and comparing against the matching register-offset header or hardware spec. Avoid manual edits unless synchronized with the source register database.
