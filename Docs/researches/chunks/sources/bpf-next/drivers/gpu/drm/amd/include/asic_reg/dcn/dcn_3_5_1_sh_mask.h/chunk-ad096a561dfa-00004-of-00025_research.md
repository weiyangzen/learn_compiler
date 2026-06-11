## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a C preprocessor register bitfield map for AMD DCN 3.5.1 display hardware. It defines `*_SHIFT` and `*_MASK` constants used by driver code to pack, extract, and update memory-mapped display registers without hard-coded bit positions.

Important visible register families:

- Display clock/DCCG controls: `OTG{1,2,3}_*_PIXEL_RATE_CNTL`, `DP_DTO{1,2,3}_PHASE/MODULO`, `DPPCLK*_DTO_PARAM`, `DPPCLK_DTO_CTRL`, `DSCCLK_DTO_CTRL`, `DENTIST_DISPCLK_CNTL`, `SYMCLK*`, `HDMICHARCLK0_CLOCK_CNTL`, `HDMISTREAMCLK*`, `DTBCLK_DTO*`.
- Audio codec/Azalia controls: many `AZALIA_F2_CODEC_*` masks for codec root/function parameters, converter format, digital converter flags, pin control, channel allocation, HBR, lipsync, channel status, keepalive, and input pin/converter equivalents.
- Performance monitoring: repeated `DC_PERFMON{0,1,2}_*` fields for event selection, counter state, counter values, interrupt status/ack, and high/low reads.
- Power gating and SoC/DMU controls: `DOMAIN{0..3,16..19}_PG_CONFIG/STATUS`, `DCPG_INTERRUPT_*`, `DC_IP_REQUEST_CNTL`, `DMU_CLK_CNTL`, `SMU_INTERRUPT_CONTROL`, `ZSC_*`, `DMU_MISC_ALLOW_DS_FORCE`.
- Display interrupt status cascade: `DISP_INTERRUPT_STATUS` through visible continuation registers `CONTINUE19`, with per-pipe OTG/OPTC/DIG/AUX/HPD events, writeback overflow, perfmon interrupts, HUBP/MPC/OPP/MMHUBBUB events, DCPG power events, DCIO errors, and Azalia endpoint audio events.

The symbols are data-only macros; there are no functions, types, includes, or executable logic in this chunk. Naming convention is consistently `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which likely integrates with register access helpers elsewhere that combine register address headers with shift/mask headers.

Dependencies are implicit: consumers must use these constants with the matching DCN 3.5.1 register address definitions and hardware documentation. The `L` suffix on masks makes them C long integer constants; most masks are 32-bit values, including high-bit masks such as `0x80000000L`.

Risks and ABI/tooling relevance:

- These constants encode hardware ABI. A wrong bit position or mask can cause silent hardware misprogramming, display instability, missed interrupts, bad clock programming, or incorrect audio behavior.
- The chunk starts and ends mid-file (`FFL` at the beginning and truncated `DISP_INTERRUPT_STATUS_C` at the end), so header guards, includes, and adjacent definitions are not visible.
- Many fields are replicated by instance number. Copy/paste or generator errors would be easy to miss, especially across `OTG`, `HUBP`, `DPP`, `DC_PERFMON`, and `DISP_INTERRUPT_STATUS_CONTINUE*` blocks.
- Some fields share a shift/mask intentionally or ambiguously, such as interrupt status and clear fields occupying the same bit in `DCCG_VSYNC_CNT_INT_CTRL`; users need write-one-to-clear semantics from the register spec or access code before modifying them.

Study notes: read this file as generated hardware metadata, not algorithmic driver logic. Useful review targets are consistency across numbered instances, mask/shift agreement, and whether consumer code uses the correct ASIC version header for DCN 3.5.1.
