## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.2 register bitfield header. It defines `#define` constants for register field shifts and masks, with no functions, structs, includes, or executable logic visible. Its purpose is to let driver code compose, extract, acknowledge, enable, and route hardware register bits by symbolic name instead of hard-coded hex literals.

Important symbol groups visible:

- `DMCU_PERFMON_INTERRUPT_STATUS4/5`: status and clear bitfields for writeback, DCCG perfmon2, MMHUBBUB, MPC, OPP, OPTC, HDA, and DSC0-DSC5 perfmon counter interrupts.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1-5`: enable masks for routing perfmon interrupts to the microcontroller, covering DMU/DIO/DCCG/HPO, HUBP0-7, HUBBUB, DPP0-7, WB0-2, MMHUBBUB, MPC/OPP/OPTC/HDA/DSC.
- `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1-5`: corresponding XIRQ/IRQ selection fields. Note that `STATUS5` orders `OPP` before `OPTC`, while `XIRQ_IRQ_SEL5` places `OPTC` at bit 1 and `OPP` at bit 2; consumers must use symbols, not positional assumptions.
- `DMCU_DPRX_INTERRUPT_STATUS1`, `_TO_UC_EN_MASK1`, `_TO_UC_XIRQ_IRQ_SEL1`: DisplayPort receiver interrupt fields for stream MSA/VBID/vertical/SDP events, DPHY error thresholds, lock/loss/des FIFO events, and AUX/I2C/CPU/message timeouts on port 0.
- `DMCU_INTERRUPT_STATUS_CONTINUE`, `_TO_UC_EN_MASK_CONTINUE`, `_TO_UC_XIRQ_IRQ_SEL_CONTINUE`, `CONT2`, `STATUS_2`, `EN_MASK_2`: DMCU/IHC interrupt continuation registers for DCPG power domain up/down events, DCCG vsync counter events, ABM events, and DCIO DPCS TX interrupts.
- `DMCU_INT_CNT_CONTINUE`, `CONT2`, `CONT3`: packed 8-bit counters for ABM high-gain-ready, light-sensor-ready, and backlight-update interrupts.
- `DMCUB_RBBMIF_SEC_CNTL`: DMCUB RBBMIF trust level and source ID fields.
- `RBBMIF_*`: timeout delay/status/interrupt/disable/status-flag fields for the RBBM interface, including per-client timeout disable bits for clients 0-38 and invalid access diagnostics.
- `DC_PERFMON2_*`: control, state, interrupt, and value fields for a DC perfmon2 block, including event select, counter mode, interrupt enable/status/ack, high/low counter value reads, and run/stop selection.
- `DC_GPU_TIMER_*`: GPU timer read and start-position fields for V update, V startup, V ready, flip, flip-away, and no-lock timing across display instances.
- `DISP_INTERRUPT_STATUS` and `DISP_INTERRUPT_STATUS_CONTINUE` through `CONTINUE25`: a chained display interrupt status map. Bit 31 is commonly a continuation bit to the next status register. Covered sources include OPTC underflow, OTG IHC events, DIG fast-training/video-disable, HPD, AUX, I2C, RBBMIF timeout, DMCU/DMCUB events, ABM, MCIF CWB/DWB, GTC sync, perfmon counters, HUBP/HUBBUB interrupts, MPCC stall, VGA CRT, audio endpoint changes, DCIO DPCS errors, DCPG power events, DSC underflow/core errors, HPO perfmon, and MMHUBBUB warmup.
- `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST2`: interrupt destination routing fields for DCCG, DMCUB mailbox/timer/general-purpose interrupts, DMU perfmon, ABM interrupts, RBBMIF timeout, DMCU internal/SCP interrupts, and ABM2-5 events.
- The chunk ends mid-definition at `DCPG_INTERRUPT_DEST__DCPG_...`, so this is not a complete view of the file.

Dependencies are purely preprocessor-level: downstream C code depends on these names matching the hardware register layout. The visible file chunk itself depends on no headers or external symbols. It is likely paired with address/offset headers and register access macros elsewhere, but those are not visible here.

Integration role: this header is ABI/binary-tooling relevant because every mask and shift encodes hardware-visible register layout. A wrong bit position can enable, clear, route, or report the wrong interrupt. The repeated `*_OCCURRED` and `*_CLEAR` fields sharing the same bit positions indicate write-one-to-clear style patterns may be used by callers, but the exact access semantics are not shown in this chunk.

Risks and study notes:

- Treat the constants as generated hardware source of truth; avoid manual edits unless synchronized with the ASIC register specification.
- Do not assume sequential register chains are complete from this chunk; it starts and ends inside the file.
- Several fields intentionally leave gaps in bit numbering, such as status continuation registers and RBBMIF/interrupt destination maps.
- Use the named `*_SHIFT` and `*_MASK` pairs together; similar-looking blocks sometimes differ in ordering or covered instances.
- Values use `L` suffixes and 32-bit masks, including high-bit masks such as `0x80000000L`; consumers should avoid signedness surprises when combining or comparing masks.
