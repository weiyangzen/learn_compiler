## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register field mask/shift header. It exposes C preprocessor constants for programming display hardware registers: every visible symbol pairs a field `__SHIFT` with a bit `MASK`, grouped by register name comments and address-block comments.

Important visible groups include interrupt routing for `DCPG`, `MMHUBBUB`, `WB`, `DCHUB`, `MPC`, `OPTC`, `OTG0`-`OTG5`, `DIG`, `I2C_DDC_HPD`, `HDCP`, `DIO`, `DCIO`, `HPD`, `AZ`, `AUX`, `DSC`, and `HPO`. These define single-bit destinations for display events such as vblank/vline/timeouts, flips, underflow/overflow, hotplug, AUX/I2C completion, HDCP auth/I2C events, audio endpoint changes, and DSC/HPO errors or wake events.

The DMU/power-management blocks define `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, SMU/DMCUB interrupt controls, deep-sleep force bits, clock-gating delay fields, per-domain power-gate config/status registers, and DCPG interrupt status/control registers for domains `0`-`3`, `16`-`19`, and `22`-`25`. The repeated `DOMAIN*_PG_CONFIG` and `DOMAIN*_PG_STATUS` layouts are uniform: force-on/gate controls and desired/FSM power-state status bits.

The DMCUB block is large and ABI-relevant for firmware/host coordination. It defines region offsets/top-address enable bits, region 3 cache-window base/top/offset fields, interrupt enable/ack/status/type fields, fault address registers, security control, memory QoS, inbox/outbox base/size/read-write pointers, timers, scratch registers, GPINT data registers, host interrupt CSR bits, and register mailbox message slots. Many data-bearing registers are full-width `0xFFFFFFFFL`; region top addresses commonly use `0x1FFFFFFFL` plus an enable bit at bit 31.

The DWB writeback blocks define clock/memory power controls, frame capture mode/rate/crop/window/source sizing, update locking, CRC setup and readback, output format/range fields, backpressure counters, overflow status/counters, and soft reset. The DWB color-processing section includes HDR multiplier, gamut remap mode and A/B matrix coefficient registers, OGAM LUT index/data/control, and extensive RAM A/B piecewise-linear region controls for B/G/R channels.

Dependencies are only preprocessor-level in this chunk: no functions, structs, includes, or conditional compilation are visible. Integration is by inclusion from AMD display driver code that needs stable symbolic access to DCN register fields instead of hard-coded bit arithmetic.

Risks are mostly hardware-contract risks. A wrong mask/shift silently writes or reads the wrong hardware bit, especially in interrupt clear/ack/status fields, power-gating controls, mailbox pointers, and DMCUB security/fault registers. The constants also encode sparse field layouts, so callers must not assume contiguous instance numbering or derive masks arithmetically unless the pattern is explicitly valid for that register group.

Study notes: treat this as register metadata, not logic. Read symbols by splitting `REGISTER__FIELD__SHIFT/MASK`; pair every write with both constants; watch for full-width fields versus packed fields; and pay close attention to duplicated layouts where register names differ only by instance number.
