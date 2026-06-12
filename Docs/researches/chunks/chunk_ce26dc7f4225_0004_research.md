# Chunk Research: chunk_ce26dc7f4225_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 6602-8820

## Scope Summary

This chunk is a generated AMD DCN 3.5.0 register shift/mask header slice. It contains only C preprocessor constants for hardware register bit fields. There are no functions, types, local variables, executable statements, inline helpers, branches, or loops.

The visible API surface is 2,219 `#define` lines: 1,119 `__SHIFT` constants and 1,100 `_MASK` constants. The mismatch is from chunk boundaries: the range starts with the tail masks of `OTG1_PIXEL_RATE_CNTL` and ends after the first three masks of `DISP_INTERRUPT_STATUS_CONTINUE19`.

Major register families covered by this chunk:

- Display clock generation and timing fields: `OTG*_PIXEL_RATE_CNTL`, `DP_DTO*_PHASE`, `DP_DTO*_MODULO`, `OTG*_PHYPLL_PIXEL_RATE_CNTL`, `DPPCLK*_DTO_PARAM`, `DPPCLK_DTO_CTRL`, `DCCG_*`, `SYMCLK*`, `DSCCLK_DTO_CTRL`, `DTBCLK_DTO*`, `HDMICHARCLK0_CLOCK_CNTL`, `HDMISTREAMCLK_CNTL`, `HDMISTREAMCLK0_DTO_PARAM`, and `DENTIST_DISPCLK_CNTL`.
- Audio clock and codec fields: `DCCG_AUDIO_DTO_SOURCE`, `DCCG_AUDIO_DTO*_PHASE`, `DCCG_AUDIO_DTO*_MODULE`, `DCCG_AUDIO_DTBCLK_DTO_*`, and a large `AZALIA_F2_CODEC_*` block for root, function, converter, pin-control, input converter, and input pin registers.
- Performance, power, DMU, timer, and status fields: `DC_PERFMON0/1/2_*`, `DOMAIN*_PG_CONFIG`, `DOMAIN*_PG_STATUS`, `DCPG_INTERRUPT_*`, `DC_IP_REQUEST_CNTL`, `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `SMU_INTERRUPT_CONTROL`, `ZSC_*`, `DMU_MISC_ALLOW_DS_FORCE`, and `DC_GPU_TIMER_*`.
- Display interrupt status chain fields: `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE19`, with the chunk ending before the `DISP_INTERRUPT_STATUS_CONTINUE19` masks are complete.

The register order is generated hardware-register order, not a software dependency order. Within each complete register group, the generator emits all shift constants first and then all mask constants.

## APIs And Data Surface

The exported surface is a set of macro constants named in the generated convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these with register-address macros from companion generated headers and driver token-pasting helpers. A field update normally clears bits with the `_MASK`, shifts a value by `__SHIFT`, then writes the resulting MMIO value.

Important API groups visible in this chunk:

- `OTG1/2/3_PIXEL_RATE_CNTL` fields expose pixel-rate source selection, DTBCLK DTO enable/status, DP DTO enable/status, add/drop pixel controls, pipe DTO source selection, DIO FIFO error bits, and DIO error count fields. `OTG1` is partial at the start; `OTG2` and `OTG3` are complete.
- `DP_DTO1/2/3_PHASE` and `DP_DTO1/2/3_MODULO` provide full 32-bit phase/modulo fields for DisplayPort DTO programming.
- `OTG1/2/3_PHYPLL_PIXEL_RATE_CNTL` exposes PHY PLL pixel-rate source and pixel-rate PLL source selection.
- DCCG and DPP clock groups expose DPP clock turn-on/off delays, per-DPP DTO phase/modulo values, SYMCLK A-E enable/source selection, soft reset bits for refclk, DVO, audio DTO, DP refclk, AMCLK, and PLL config interfaces, DPPCLK DTO double-buffer controls, DTBCLK DTO phase/modulo values, HDMI stream/char clock controls, gate-disable bits, and dentist DISPCLK divider/change-status fields.
- Audio DTO groups expose audio DTO source selection, DTO selection, 512FBR DTO selection bits, audio DTO phase/module registers, and audio DTBCLK DTO phase/modulo.
- `DCCG_VSYNC_*` groups expose OTG latch values, VSYNC counter enable/reset/select/state fields, and VSYNC counter interrupt enable/ack/mode/polarity/status fields.
- `AZALIA_F2_CODEC_*` groups define HDA/HDMI audio codec data such as vendor/device ID, revision, subordinate node counts, power state, subsystem ID bytes, converter format, channel/stream ID, digital converter controls, stripe control, ramp rate, GTC embedding, widget capabilities, pin sense, default configuration bytes, speaker/channel allocation, audio descriptors, multichannel enable groups, lipsync, HBR, sink-info index/data, channel status, coding type, format-change status, keepalive, input status, and infoframe fields.
- `DC_PERFMON0/1/2_*` groups define performance counter selection/configuration, counter state, perfmon enable/control, current-value interrupt/misc fields, high/low counter values, and current-value low registers.
- `DOMAIN0/1/2/3/16/17/18/19_PG_CONFIG` and matching `_PG_STATUS` groups define power force-on, power gate, desired power state, and PGFSM power status fields for display power domains.
- `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_STATUS_2`, and `DCPG_INTERRUPT_CONTROL_1` define power-domain interrupt status and mask/control bits.
- `DMU_CLK_CNTL`, `SMU_INTERRUPT_CONTROL`, `ZSC_CNTL`, `ZSC_CNTL2`, `DMU_MISC_ALLOW_DS_FORCE`, and `ZSC_STATUS` define display microcontroller, SMU interrupt, zero-speed clock, and deep-sleep force/status controls.
- `DC_GPU_TIMER_*` groups define timer start positions for v-update/vstartup and timer read control fields.
- `DISP_INTERRUPT_STATUS*` groups expose a chained interrupt summary bitmap across display blocks, including OTG timing interrupts, HUBP/HUBBUB/OPP/OPTC/perfmon interrupts, DMCUB outbound mailbox interrupts, GPIO pad interrupts, DPCS IHC error interrupts, DCPG power-down interrupts, AZ endpoint audio events, and DIGG DP fast-training/video-stream-disable events.

## Control Flow And Programming Model

There is no direct control flow in this header. Runtime behavior is implied by how AMD display code consumes these constants:

1. DCN 3.5 resource, IRQ, DMUB, clock, audio, and power-management code includes this generated shift/mask header with the matching offset header.
2. Driver list macros build per-block `*_shift` and `*_mask` tables by token-pasting register and field names into these generated macro identifiers.
3. Register helpers such as `REG_UPDATE`, `REG_SET`, `REG_READ`, and block-specific wrappers use the tables to update MMIO fields.
4. Hardware then acts on the programmed fields: clocks are enabled or gated, DTO ratios are applied, resets are asserted/deasserted, audio codec state is exposed or updated, power domains change state, counters count, and interrupt status bits are reported.

The chunk contains many control/status/clear-style fields but does not encode access semantics. For example, fields named `*_STATUS`, `*_ACK`, `*_CLEAR`, `*_MASK`, `*_ENABLE`, or `*_INTERRUPT` require consumers to know whether they are read-only, write-one-clear, write-one-set, latched status, or read/write controls from the hardware spec and surrounding driver code.

The display interrupt status groups form an implied chained status walk: each `DISP_INTERRUPT_STATUS_CONTINUE*` register has a continuation bit at bit 31 pointing to the next status register. This chunk includes `DISP_INTERRUPT_STATUS` through the beginning of `DISP_INTERRUPT_STATUS_CONTINUE19`; downstream IRQ service code must interpret the chain consistently with IRQ source metadata.

## State Represented

The macros describe hardware state layout, not software-owned state. The main state categories visible here are:

- Pixel, display, symbol, DSC, HDMI, and audio clock state: DTO phase/modulo values, DTO enable/double-buffer flags, clock source selectors, clock enable bits, gate-disable fields, soft-reset bits, and dentist DISPCLK divider/change state.
- Timing and synchronization state: VSYNC latch values, VSYNC counter enable/reset/selection, counter state, interrupt mode/polarity/ack/status, OTG pixel-rate controls, and GPU timer start/read positions.
- Audio codec state: HDA/Azalia node capabilities, power-state fields, converter format/channel/stream settings, digital converter configuration, pin configuration, pin sense, channel/speaker allocation, multichannel enable state, lipsync/HBR/keepalive settings, sink info, channel status, input status, and infoframe contents.
- Performance monitoring state: perf counter configuration, counter selection, counter state, perfmon enable and sampling controls, current-value interrupt settings, and high/low counter snapshots for perfmon instances 0, 1, and 2.
- Power-management state: domain power force-on/gate controls, desired power state, PGFSM status, DCPG interrupt status/masks, DC IP request, DMU clock deep-sleep flags, SMU interrupt control, and zero-speed clock status.
- Interrupt state: a broad display interrupt summary chain covering OTG events, HUBP/HUBBUB events, DMCUB events, GPIO events, DPCS errors, DCPG power-down, audio endpoint events, and DIGG DP events.

Several fields are full 32-bit data payloads, such as DTO phase/modulo values, codec descriptors, sink-info data, LPIB values, timer reads, and perfmon low counter values. Many others are single-bit control or status fields, with packed multi-bit fields for source selectors, dividers, counters, IDs, channel maps, and capability values.

## Dependencies

Direct dependencies are preprocessor-level:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c` include `dcn/dcn_3_5_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` initializes `dccg_shift` and `dccg_mask` with `DCCG_MASK_SH_LIST_DCN35(__SHIFT)` and `DCCG_MASK_SH_LIST_DCN35(_MASK)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn35/dcn35_dccg.h` defines `DCCG_MASK_SH_LIST_DCN35`, which directly references visible fields such as `DPPCLK_DTO_CTRL__DPPCLK*_DTO_DB_EN`, `DPPCLK0_DTO_PARAM`, `HDMICHARCLK0_CLOCK_CNTL`, `HDMISTREAMCLK_CNTL`, `OTG*_PIXEL_RATE_CNTL`, `DCCG_AUDIO_DTO_SOURCE`, `DENTIST_DISPCLK_CNTL`, and `SYMCLK*`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/pg/dcn35/dcn35_pg_cntl.h` defines power-gate register and mask/shift lists that consume the visible `DOMAIN*_PG_CONFIG`, `DOMAIN*_PG_STATUS`, and `DC_IP_REQUEST_CNTL` fields.
- `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h` maps AZ endpoint audio format/enabled/disabled events and DIGG DP events to `DISP_INTERRUPT_STATUS_CONTINUE19` field names visible at the end of this chunk.
- Audio programming paths in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_audio.c` use the broader Azalia register model. This chunk defines `AZALIA_F2_*` fields, while many common display audio helpers use endpoint or `AZALIA_F0_*` naming; the generated offset and resource mapping decide which node/register variant is used for a specific ASIC path.

The matching generated offset header is required for MMIO addresses. This file supplies only field positions and masks. Enum values for fields such as converter sample rate, bits per sample, stream type, source selectors, power states, divider values, and interrupt source IDs are outside this chunk, with some Azalia-related enums in generated SOC enum headers.

## Risks And Invariants

Key risks:

- Bit layout correctness is critical. A wrong shift or mask can program the wrong clock, reset, power, audio, perfmon, or interrupt bit and lead to display instability, audio failures, missed interrupts, power-gating failures, or bad diagnostics.
- Token spelling is API. Driver field-list macros synthesize names from register and field tokens. Renaming a macro, changing instance digits, or changing suffixes such as `__SHIFT` and `_MASK` breaks table initialization or silently disconnects a field from its consumer.
- The chunk starts and ends inside register groups. Treating the slice as a complete standalone register set would miss the start of `OTG1_PIXEL_RATE_CNTL` and most masks for `DISP_INTERRUPT_STATUS_CONTINUE19`.
- Several complete groups are replicated by instance number, such as `OTG2`/`OTG3`, `DPPCLK0` through `DPPCLK3`, `DTBCLK_DTO0` through `DTBCLK_DTO3`, `SYMCLKA` through `SYMCLKE`, `DC_PERFMON0` through `DC_PERFMON2`, and multiple power domains. Instance-to-instance divergence should be assumed generated and hardware-specific, not hand-edited casually.
- Many registers mix controls with status or acknowledgement bits. Read-modify-write code must avoid accidentally acknowledging interrupts, clearing status, forcing resets, or changing gate controls while updating adjacent fields.
- The field names do not carry width or range validation beyond masks. Callers must ensure values fit the field before shifting, or rely on helpers that mask values correctly.
- Reserved or undocumented semantic values are not described here. The presence of a bit mask does not imply every numeric value is legal or safe.

Useful invariants:

- Complete register groups normally provide one shift and one mask per field.
- Full-width payload fields use `0xFFFFFFFFL`; narrow fields use masks that align with the visible shift.
- Continuation bits in `DISP_INTERRUPT_STATUS*` groups consistently use bit 31 (`0x80000000L`) to point to the next status register.
- Power-domain config groups use a repeated two-field pattern: `DOMAIN_POWER_FORCEON` and `DOMAIN_POWER_GATE`. Matching status groups use `DOMAIN_DESIRED_PWR_STATE` and `DOMAIN_PGFSM_PWR_STATUS`.
- Perfmon instances 0, 1, and 2 follow the same register schema: `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.

## Unresolved Cross-Chunk References

- Lines before 6602 contain the start of `OTG1_PIXEL_RATE_CNTL`, including shifts and earlier masks for pixel-rate source, DTO enable/status, add/drop pixel, and related fields. This chunk contains only the final five masks for that register.
- OTG0 pixel-rate, DP DTO0, PHYPLL0, and related pipe-0 clock fields are outside this chunk; this range covers OTG1 tail plus OTG2 and OTG3.
- Several DCN 3.5 DCCG fields referenced by `DCCG_MASK_SH_LIST_DCN35`, such as `DPPCLK_CTRL`, `PHY*SYMCLK_CLOCK_CNTL`, `DPSTREAMCLK_CNTL`, `OTG_PIXEL_RATE_DIV`, `DTBCLK_P_CNTL`, and later gate-disable registers, are outside this line range.
- `DISP_INTERRUPT_STATUS_CONTINUE19` is incomplete. This chunk has all visible shifts for AZ endpoint format/enabled/disabled events, DIGG DP fast-training, DIGG DP video stream disable, and the continue-to-20 bit, but only masks for endpoint0-2 format-changed events. The remaining masks and `DISP_INTERRUPT_STATUS_CONTINUE20` are in the next chunk.
- The offset/address definitions for every register are outside this file or outside this chunk. This report covers only field positions and masks, not register addresses.
- Runtime call paths for audio programming, DCCG clock programming, power gating, perfmon setup, timer reads, and IRQ handling are outside the chunk. The chunk identifies the available bit-field surface but not every higher-level policy that uses it.
- Semantic enumerations for Azalia converter formats, audio capabilities, DTO source selectors, clock divider values, power states, and interrupt source IDs must be resolved from generated enum headers, hardware documentation, or higher-level AMD display code.
