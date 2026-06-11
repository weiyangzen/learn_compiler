## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a generated register-field mask header for AMD DCN 3.0 display hardware. It exposes only preprocessor constants, using the standard `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD__MASK` naming scheme so driver code can pack/unpack MMIO bitfields without hardcoding literals.

Purpose and important symbols:
- `DISP_INTERRUPT_STATUS_CONTINUE22` through `...25` define interrupt-status bit layouts for later display interrupt banks. Visible events cover DCPG power-up/down, ABM ready/update, OTG v-update/DRR, DSC underflow/core errors/perfmon, DMCUB inbox/outbox/timer/general-data/undefined-address faults, and MMHUBBUB warmup.
- `DC_GPU_TIMER_START_POSITION_*` registers define per-display timing positions for `VREADY`, `FLIP`, `V_UPDATE_NO_LOCK`, and `FLIP_AWAY`.
- `*_INTERRUPT_DEST` registers (`DCCG`, `DMU`, `DCPG`, `MMHUBBUB`, `DCHUB`, `DPP`, `MPC`, `OPTC`, `OTG0..5`, `DIG`, `I2C_DDC_HPD`, `HPD`, `AZ`, `AUX`, `DSC`) encode interrupt routing/destination selection across DCN blocks.
- The `dce_dc_dmu_dmcub_dispdec` block describes DMCUB control/state surfaces: region base/top/offset windows, inbox/outbox ring buffers, interrupt enable/ack/status/type, security/fault registers, GPINT mailboxes, timers, scratch registers, and power/control knobs (`DMCUB_CNTL`, `DMCUB_SEC_CNTL`, `DMCUB_MEM_CNTL`).
- The `mcif_wb*` and `mmhubbub*` blocks define writeback buffer manager, watermark/QoS, arbitration, memory power, warmup, and VMID controls.
- `DC_PERFMON3_*` and visible start of `DC_PERFMON4_*` define display perf-counter programming/state registers.
- `AZF0STREAM0..7_*` and `AZ_CLOCK_CNTL` define Azalia/HDA stream register access and audio clock gating.

Dependencies and integration role:
- This header depends on companion register-address headers and on caller-side bitfield helper macros/functions elsewhere in the DRM AMD display stack.
- It is part of the hardware ABI layer between the DCN driver and silicon/FW blocks such as DMCUB, HUBP/HUBBUB, OTG/OPTC, AUX/HPD, DSC, and Azalia audio.
- Address-block comments partition constants by hardware IP block, which is how surrounding driver code likely selects the right definitions for a given engine.

Risks:
- Manual edits are high risk; these tables are almost certainly generated from hardware specs and must stay aligned with the corresponding register-offset definitions.
- Bitfield misuse is easy because many registers repeat similar names across instances (`OTG0..5`, `ABM0..5`, `DSC0..5`, `HUBP0..7`).
- Several continuation/status banks use bit 31 as a link/continuation flag (`...CONTINUE23_MASK`, etc.); code that treats these as ordinary event bits can mis-handle interrupt traversal.
- The chunk starts mid-token (`K 0x80000000L`), so the very first visible definition is incomplete in this excerpt.

Study notes:
- Read by block: interrupt status/destination, then DMCUB control, then MCIF/MMHUBBUB, then perfmon/audio.
- Treat each register comment as the canonical grouping boundary.
- For review/debugging, pair `SHIFT` and `MASK` macros rather than reading either in isolation; the pattern is consistent and reveals field width/placement quickly.
