## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5 register bitfield mask/shift header. It contains only C preprocessor constants, no functions or types. Its purpose is to let AMD display driver code construct, extract, route, enable, acknowledge, and inspect hardware register fields using symbolic names instead of raw bit positions.

Important symbol families visible here:

- `DISP_INTERRUPT_STATUS_CONTINUE19` through `CONTINUE25`: display interrupt status continuation registers. These map bit positions and masks for audio endpoint events, OTG timing events, I2C/DDC events, DIG fast-training/video-stream-disable events, DCPG power events, DSC perf counters, DMCUB mailbox/timer/data interrupts, DPIA, HPO perf counters, and MMHUBBUB warmup.
- `*_INTERRUPT_DEST`: interrupt destination routing registers for DCCG, DMU/DMCUB, DCPG, MMHUBBUB, WB, DCHUB/HUBP, DPP, MPC, OPP, OPTC, OTG0-OTG5, DIG, I2C/DDC/HPD, DIO/DCIO, AZ audio, AUX, DSC, and HPO.
- `DMCUB_*`: register fields for DMCUB security, RBBMIF access/timeout handling, region address windows, mailbox inbox/outbox pointers, timers, scratch registers, control/reset, GPINT data, fault addresses, memory power, processor ID, and interrupt enable/ack/status/type.
- `MCIF_WB_*`, `MMHUBBUB_*`, `WBIF0_*`, `DMU_IF_*`: writeback buffer manager, MMHUBBUB warmup/QoS/power/clock/reset, WBIF outstanding counters, and DMU interface error fields.
- `DC_PERFMON3_*` and the start of `DC_PERFMON4_*`: performance monitor counter control, state, value, interrupt, and read-select fields.
- `AZF0STREAM*` and `AZ_CLOCK_CNTL`: Azalia audio stream register index/data access and clock gating fields.

Dependencies are implicit: this header is meant to be included by AMDGPU/DC display code that knows the corresponding register addresses, likely from sibling `*_offset.h` or register definition headers. The constants are ABI/binary-tooling relevant because they encode the exact hardware register layout; user space does not call this directly, but kernel behavior depends on these values matching silicon.

Integration role: consumers combine these `__SHIFT` and `_MASK` macros with register read/write helpers to program DCN 3.5 display hardware. The continuation interrupt fields form a chained status model where bit 31 often indicates another `DISP_INTERRUPT_STATUS_CONTINUE*` register. Destination masks configure where hardware interrupt sources are routed. DMCUB fields support firmware communication and fault handling. MCIF/MMHUBBUB fields support display writeback and memory-side behavior.

Risks and gotchas:

- The chunk begins mid-token: `AZ_IHC_ENDPOINT0_AUDIO_FORMAT_CHANGED_INT_MASK` appears without the leading `#define DISP_INTERRUPT_STATUS_CONTINUE19__`, so this is not a complete-file view.
- Many fields are repetitive and index-sensitive; an off-by-one in endpoint, OTG, HUBP, DPP, DSC, or buffer number would silently program the wrong hardware bit.
- Some names appear typo-preserved from hardware specs, e.g. `OCCURED` and `INTERRPUT`; code must use the exact macro spelling.
- `MCIF_WB_WATERMARK__MCIF_WB_CLI_WATERMARK_MASK__SHIFT` is duplicated in the visible chunk, which may be generated duplication rather than handwritten intent.
- Several full-register fields use `0xFFFFFFFFL`; callers must use appropriately sized unsigned register types to avoid sign-extension or width surprises.
- Security/fault controls such as `DMCUB_SEC_CNTL`, region top-address enable bits, whitelist invalid access, and RBBMIF timeout masks are especially sensitive because incorrect programming can hide faults or break firmware isolation.

Study notes: read this file as a hardware contract, not normal application code. The naming pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; masks should correspond to shifted field widths. Repeated units reveal hardware scale in this chunk: up to 8 HUBP/DPP/audio endpoints, 6 OTG/DSC instances in several display paths, 4 MCIF writeback buffers, and DMCUB mailbox pairs. For debugging display interrupts, start with the relevant `DISP_INTERRUPT_STATUS_CONTINUE*` source bit, then find the matching `*_INTERRUPT_DEST`, enable/ack/status register, and hardware block-specific control field.
