# Chunk Research: chunk_0398273afcfc_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 52385-54801

## Scope

This chunk is part of the generated DCN 4.2.0 ASIC register shift/mask header for AMD display hardware. It contains C preprocessor constants only: no functions, types, storage, or executable statements. The exported surface is a dense set of `#define` macros whose names encode register blocks, register names, bitfield names, and whether the value is a bit shift or mask.

The line window starts inside the APG6 memory-power register block, then covers most of the instance-1 HPO DisplayPort stream stack, all of the instance-2 HPO DisplayPort stream stack present in this repeated pattern, and the beginning of instance 3 through the first VPG8 immediate-update mask. The chunk ends mid-register at `VPG8_VPG_GSP_IMMEDIATE_UPDATE_CTRL`.

## APIs And Register Macro Surface

The public API in this chunk is the set of register field constants consumed by AMD display code through generated register-list macros and register access helpers. Every field generally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major address blocks and macro families visible here:

- `APG6`, `APG7`, `APG8`: audio packet generator debug and memory-power fields. The chunk starts with the final two `APG6_APG_MEM_PWR` masks whose shifts are in the previous chunk; later APG7 and APG8 include complete debug generator and memory power definitions.
- `DME6`, `DME7`, `DME8`: Display Metadata Engine control and memory-control fields. These expose metadata hubp requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable fields, missed-transmission status and clear fields, plus DME memory power force/disable/state/default low-power fields.
- `VPG6`, `VPG7`, `VPG8`: Video Packet Generator generic-packet access/data fields, GSP frame-update control fields, immediate-update control fields, generic status, memory power, and ISRC data access. VPG8 is incomplete in this chunk because the line range cuts off after `VPG_GENERIC0_IMMEDIATE_UPDATE_MASK`.
- `DP_SYM32_ENC1`, `DP_SYM32_ENC2`: 32-symbol DisplayPort stream encoder fields. These cover encoder enable/reset/status, video FIFO, MSA double buffering, pixel format, MSA0-MSA8 payload registers, horizontal blanking, SDP generic-stream packet controls 0-14, SDP audio controls, metadata packet control, VBID/stream/panel replay controls, CRC controls/results/status, symbol count, ALPM sleep/wake/request/ready/hardware/status/start/interrupt controls, memory power, and spare register fields.
- `DP_LINK_ENC1`, `DP_LINK_ENC2`: link encoder clock-control and spare fields.
- `DP_DPHY_SYM321`, `DP_DPHY_SYM322`: DisplayPort DPHY symbol32 control/status, SAT update, virtual-channel rate controls, SAT VC0-VC3 and status registers, eDP config/ASSR, ALPM sleep/wake/control, test pattern config, PRBS seeds, custom test-pattern words, error status, symbol count status, and symbol count control.
- `DP_STREAM_ENC2`, `DP_STREAM_ENC3`: stream encoder clock control, input/audio muxing, clock-ramp FIFO status/control, and spare fields. `DP_STREAM_ENC1` is only represented by the tail context before this chunk; its corresponding support blocks start at APG6/DME6/VPG6/DP_SYM32_ENC1 inside this chunk.

There are no callable C APIs in this chunk. The API contract is compile-time availability and correctness of numeric constants for register access code.

## Control Flow

There is no runtime control flow. The only ordering is source-order grouping:

1. Tail of APG6 memory power masks.
2. Instance-1 DME6 and VPG6 blocks.
3. Instance-1 `DP_SYM32_ENC1`, `DP_LINK_ENC1`, and `DP_DPHY_SYM321` blocks.
4. Instance-2 `DP_STREAM_ENC2`, APG7, DME7, VPG7, `DP_SYM32_ENC2`, `DP_LINK_ENC2`, and `DP_DPHY_SYM322` blocks.
5. Start of instance-3 `DP_STREAM_ENC3`, APG8, DME8, VPG8 blocks.

At compile time, C sources include this header and use the macros in register descriptor tables or `REG_SET`/`REG_UPDATE`-style helpers. At runtime, those helpers are responsible for actual control flow, read/modify/write semantics, polling, and hardware ordering. This chunk only supplies field positions and masks.

## State Model

The chunk describes hardware register state but does not own software state.

Important hardware state represented by the macros includes:

- Metadata engine state: DME enable, stream type, DB pending/taken handshake, disable, missed transmission status, and clear bits.
- Packet update state: VPG generic packet index/data, frame-update and immediate-update request bits for generic packets 0-14, plus corresponding pending bits.
- Lock/conflict state: VPG generic lock status, conflict occurred, and conflict clear.
- Memory power state: APG, DME, VPG, and DP_SYM32 memory power disable/force/state/default low-power fields.
- DP stream state: encoder enable/reset/reset-done, video FIFO enable/reset/reset-done/overflow, pixel format, video MSA, VBID, stream enable, panel replay enable, CRC control/result/status, and symbol counters.
- Secondary data packet state: SDP generic stream packet controls 0-14 with continuous transmission, line number, priority, and line reference fields; audio packet payload/metadata controls.
- ALPM state: sleep/wake line numbers, ignore flags, TP1 duration, enable/status, interrupt enable/clear/status.
- DPHY/link state: clock enable, link encoder clocks, DPHY enable/reset/link-rate status, VC rate/count fields, SAT values/status, eDP ASSR values, test pattern mode, PRBS seeds, custom test pattern data, error counters/status, and symbol-count enable/clear/status.

The constants use `L`-suffixed integer literals and are suitable for bitwise composition into 32-bit register values. A few audio/controller-like masks in this file elsewhere are narrower, but this chunk's DP/VPG/DME blocks are predominantly 32-bit register fields.

## Dependencies And Integration

This header is protected by `_dcn_4_2_0_SH_MASK_HEADER` and is included by DCN 4.2 display code such as:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`

The chunk is paired with companion generated headers in the same ASIC register set, especially the address/header files that define register offsets and instance lists. The shift/mask names must stay aligned with those register offset macros and with DCN 4.2 register table initializers. The same naming pattern also appears in older DCN headers, which suggests this file is generated from hardware register descriptions and consumed by common display code using per-generation include selection.

## Risks

- A wrong shift or mask silently corrupts hardware register programming because all downstream register helper code trusts these generated constants.
- Because this chunk covers repeated instance families, copy-generation mistakes can affect only one stream instance (`6/7/8`, `ENC1/2/3`, `SYM321/322`) while leaving neighboring instances correct, making failures topology-dependent.
- The range starts mid-register (`APG6_APG_MEM_PWR`) and ends mid-register (`VPG8_VPG_GSP_IMMEDIATE_UPDATE_CTRL`), so chunk-local validation cannot prove those two register definitions are complete.
- Field clear bits such as `METADATA_DB_TAKEN_CLR`, `METADATA_TRANSMISSION_MISSED_CLR`, `VPG_GENERIC_CONFLICT_CLR`, CRC clears, ALPM interrupt clears, and DPHY error clears may be write-one-to-clear or otherwise side-effectful in hardware. The mask definitions themselves do not encode access type, so consumers need the register specification or higher-level access wrappers.
- Status and pending bits share registers with control bits in several blocks. Incorrect read/modify/write usage by consumers can accidentally preserve, clear, or trigger state, but that behavior is outside this generated header.
- The repeated `SDP_GSP_CONTROL0` through `CONTROL14` families have many similar line-number and priority fields. Human edits would be especially error-prone; this should remain generated.

## Unresolved Cross-Chunk References

- The beginning of `APG6_APG_MEM_PWR` is in the previous chunk: this line range only includes `APG_MEM_PWR_STATE_MASK` and `APG_MEM_DEFAULT_LOW_POWER_STATE_MASK`, not the corresponding shifts or earlier masks.
- The full `DP_STREAM_ENC1` clock/input/audio/FIFO/spare block begins before line 52385; this chunk continues from its associated APG6/DME6/VPG6/DP_SYM32_ENC1 support blocks.
- The `VPG8_VPG_GSP_IMMEDIATE_UPDATE_CTRL` block continues after line 54801 with the remaining immediate-update masks, pending masks, VPG8 status, memory power, ISRC fields, and then the `DP_SYM32_ENC3` block.
- Whole-file consumers depend on companion address-register macros outside this chunk, likely in `dcn_4_2_0_offset.h` or related generated files. This chunk alone cannot map any mask/shift macro to a numeric register offset.
- No access permissions, reset values, volatility semantics, or write-one-to-clear semantics are visible in this shift/mask header. Those details must come from the hardware register source used to generate the file or from higher-level AMD display code.
