## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a hardware register field mask/shift header for AMD DCN 3.6.0 display hardware. It contains only C preprocessor definitions: no functions, types, or executable logic are visible. The file is likely consumed by low-level register access code that needs symbolic bit positions for display, interrupt, power-gating, and DMCUB control registers.

Important visible groups:

- `DISP_INTERRUPT_STATUS_CONTINUE13` through `DISP_INTERRUPT_STATUS_CONTINUE25`: interrupt status bit definitions for HUBBUB/HUBP, DCPG power events, DCIO/DIG/AZ audio, OTG timing events, DSC, DMCUB, DPIA, HPO, and MMHUBBUB.
- `*_INTERRUPT_DEST` registers: destination-routing masks for interrupt sources across DCCG, DMU, DCPG, DCHUB, DPP, MPC, OPP, OPTC, OTG0-5, DIG, I2C/DDC/HPD, DIO/DCIO, AZ, AUX, DSC, and HPO.
- `DC_GPU_TIMER_START_POSITION_*`: compact 3-bit fields for per-display timer start positions for `VREADY`, `FLIP`, `V_UPDATE_NO_LOCK`, and `FLIP_AWAY`.
- `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `ZSC_*`, `DMU_MISC_ALLOW_DS_FORCE`: DMU/display clock, power, low-power, and SoC-access controls.
- `DOMAIN*_PG_CONFIG`, `DOMAIN*_PG_STATUS`, `DCPG_INTERRUPT_*`: display power-gating domain control/status and interrupt mask/clear bits for domains `0-3`, `16-19`, and `22-25`.
- `DMCUB_REGION*`, `DMCUB_INTERRUPT_*`, inbox/outbox, timers, scratch registers, `DMCUB_CNTL`: DMCUB firmware memory windowing, interrupt enable/ack/status/type, mailbox pointers, timer triggers, fault addresses, security control, and scratch state.

Dependencies are purely symbolic: these macros depend on matching register address definitions and register read/write helpers elsewhere. The visible pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; consumers must combine both correctly when extracting or setting fields.

Integration role: this header is ABI-adjacent hardware description data. It forms the contract between the AMD display driver and DCN 3.6.0 register layout. Any mismatch can route interrupts incorrectly, clear the wrong status bit, misconfigure DMCUB firmware memory, or break power-gating state transitions.

Risks and study notes:

- The chunk begins mid-definition, so context before `DISP_INTERRUPT_STATUS_CONTINUE13` is unavailable.
- Bit 31 is often a continuation flag, e.g. `DISP_INTERRUPT_STATUS_CONTINUE*_MASK 0x80000000L`, indicating chained interrupt-status registers.
- Several register families are repetitive and index-based; off-by-one errors are easy when mapping logical pipe/OTG/HUBP/DSC numbers.
- `I2C_DDC_HPD_INTERRUPT_DEST` contains `INTERRPUT` in `DC_I2C_DDCVGA_READ_REQUEST_INTERRPUT_DEST`; consumers must use the generated spelling exactly.
- Do not hand-edit these values casually. Verification should compare against the authoritative ASIC register source for DCN 3.6.0.
