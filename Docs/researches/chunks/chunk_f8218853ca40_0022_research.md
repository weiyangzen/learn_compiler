# Chunk Research: chunk_f8218853ca40_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`  
Line range: 46548-48865

## Scope

This chunk is a generated-style C preprocessor register field map for DCN 3.5 display hardware. It contains only `#define` constants for bit shifts and masks; it declares no functions, structs, enums, inline helpers, storage, or executable control flow. The public API surface is the macro namespace consumed by AMDGPU display code and register-access helper macros elsewhere in the driver.

## APIs And Register Families

- Azalia/HDA controller and endpoint fields:
  - `AZCONTROLLER1_CORB_*`, `RIRB_*`, immediate command/response, DMA position, and related output/input endpoint macros define command ring, response ring, immediate verb, codec address, busy/result-valid, and DMA position buffer fields.
  - Generic HDA-style `GLOBAL_CAPABILITIES`, version, payload capability, global control/status, wake, state-change, interrupt control/status, wall clock, stream synchronization, and CORB base-address fields follow.
  - `AZCONTROLLER0_WALL_CLOCK_COUNTER_ALIAS` and `AZCONTROLLER1_WALL_CLOCK_COUNTER_ALIAS` expose alias wall-clock fields.
  - Later `AZALIA_*`, `AZ_CLOCK_CNTL`, and `AZ_MEM_GLOBAL_PWR_REQ_CNTL` define payload capability packing, clock gating, turn-on/off delays, and global memory power request disable fields.
- DCE/DCCG/clock gating:
  - `DCE_VERSION` exposes major/minor version fields.
  - `DCCG_GATE_DISABLE_CNTL5`, `DCCG_GATE_DISABLE_CNTL2`, and `DCCG_GATE_DISABLE_CNTL6` define root gate disable bits for `SYMCLK[A-E]`, PHY symbol clocks, `DPPCLK[0-3]`, `DSCCLK[0-3]`, and `HDMISTREAMCLK0`.
  - `SYMCLK[A-E]_CLOCK_ENABLE`, `PHY[A-E]SYMCLK_CLOCK_CNTL`, `DSCCLK_DTO_CTRL`, `DPPCLK_CTRL`, and `SYMCLK_PSP_CNTL` define per-clock enable/source-select/force-on controls.
- DMCUB/DMU and power/interruption fields:
  - `DMCUB_RBBMIF_SEC_CNTL`, `DMCUB_SEC_CNTL`, `DMCUB_REGION3_TMR_AXI_SPACE`, and `DMCUB_SCRATCH16` through `DMCUB_SCRATCH23` define security-level, timer AXI-space, interrupt status, and scratch-register fields.
  - `DMU_CLK_CNTL`, `DMCUB_SMU_INTERRUPT_CNTL`, `ZSC_CNTL`, `DMU_*_CGTT_BLK_CTRL_REG`, `ZPR_CLK_UNGATE_DELAY`, and `LONO_MEM_PWR_REQ_CNTL` define clock-source, deep-sleep clock-stop, gate-disable, SMU message interrupt, LONO/ZSC power, delay, and memory request controls.
- Display interrupt and display power-gating:
  - `DISP_INTERRUPT_STATUS_CONTINUE23`, `DISP_INTERRUPT_STATUS_CONTINUE25`, and `DCPG_INTERRUPT_DEST2` define status/destination masks for DCPG domains 22-25 and DSC0-5 underflow/core-error interrupts.
  - `DOMAIN22_PG_CONFIG/STATUS` through `DOMAIN25_PG_CONFIG/STATUS`, `DCPG_INTERRUPT_STATUS_3`, `DCPG_INTERRUPT_CONTROL_2`, and `DCPG_INTERRUPT_CONTROL_3` define power force/gate/status and interrupt mask/clear fields for late DCPG domains. `DCPG_INTERRUPT_CONTROL_2` begins before this chunk's domain-22 group and appears to cover domains 16-19, while `DCPG_INTERRUPT_CONTROL_3` covers domains 22-25 completely.
- DCHUBBUB and SDPIF:
  - `DCHUBBUB_ARB_QOS_FORCE`, `DCHUBBUB_ARB_DRAM_STATE_CNTL`, `DCHUBBUB_ARB_USR_RETRAINING_CNTL`, watermark registers A-D, host-VM control, watermark change control, and MALL control define p-state, c-state, user retraining, watermark, HostVM, and MALL state fields.
  - `DCHUBBUB_SDPIF_CFG[0-2]`, `DCHUBBUB_SDPIF_PIPE_SEC_LVL`, `DCHUBBUB_SDPIF_PIPE_NOALLOC`, `DCHUBBUB_SDPIF_PIPE_DMDATA_SEC_LVL`, `DCHUBBUB_SDPIF_PIPE_DCCMETA_SEC_LVL`, `DCHUBBUB_SDPIF_PIPE_CURSOR0_SEC_LVL`, `DCHUBBUB_SDPIF_PIPE_GPUVM_SEC_LVL`, and `SDPIF_REQUEST_RATE_LIMIT` define SDPIF security/noalloc/rate-limit fields for pipes 0-3.
- HUBP/HUBPREQ/HUBPRET instances:
  - `HUBP0` through `HUBP3` repeat the same masks for HUBP clock control, VM page config, MALL config, sub-viewport start-line fields, debug registers, and MALL status bits.
  - `HUBPREQ0` through `HUBPREQ3` repeat UCLK p-state force and status registers for MPTE row readiness, chunk request coordinates, self-refresh, p-state change allowance, user retraining, QoS urgent, vblank, HUBP enable, recovery/flush, and flip-active state.
  - `HUBPRET0` through `HUBPRET3` expose read-line vblank maximum fields.
- DPP and MPCC:
  - `DPP_TOP0_DPP_CONTROL` through `DPP_TOP3_DPP_CONTROL` define DPP fine-grain clock-gating repeat-disable fields.
  - `MPCC0_MPCC_MOVABLE_CM_LOCATION_CONTROL` through `MPCC3_*` define movable color-management location control/current bits.
  - `MPCC_MCM0_*` defines a large color-management macro set: shaper control, offsets/scales, LUT index/data/write enable, shaper RAM A/B region start/end metadata, 3D LUT index/data/read-write/output norm/offset/scale, 1D LUT control/index/data/LUT-control, 1D LUT RAM A/B PWL region metadata, and memory power control for shaper/3DLUT/1DLUT blocks.
  - `MPCC_MCM1_*` starts a second MPCC MCM instance with shaper control, offsets/scales, LUT metadata, and RAMA region definitions through the `REGION_14_15` mask group. The final region group is cut off at line 48865.

## Control Flow

There is no runtime control flow in this chunk. The implicit flow is compile-time macro substitution: driver source code includes this header, then register helpers combine a register value with a `*_MASK` and `*_SHIFT` pair to extract, clear, or insert a field. The order of macros follows hardware register blocks and instances, not an algorithm.

## State Model

The chunk defines symbolic access to hardware state rather than owning software state. The named fields describe:

- Audio controller ring state, immediate command state, DMA position buffer state, global HDA controller state, stream interrupt state, and wall-clock counters.
- Display clock and clock-gating state for symbol clocks, PHY symbol clocks, DPP clocks, DSC clocks, DMU clocks, Azalia clocks, and DPP top blocks.
- Power-gating state for DCPG domains 22-25, LONO/ZSC, Azalia memory, DWB, component buffer, and MPCC MCM SRAM-backed LUT memories.
- Interrupt status, destination, mask, and clear state for streams, controller global interrupts, DCPG domain events, DSC events, DMCUB events, and SMU messages.
- Display memory path state including DCHUBBUB arbitration, p-state/c-state gating, SDPIF security/noalloc configuration, HUBP MALL use, HUBPREQ p-state force/status, and MPCC color LUT contents/configuration.

Because all fields are hard-coded masks and shifts, correctness depends on alignment with the generated register address header and the ASIC hardware specification.

## Dependencies

- This header is expected to be consumed with sibling DCN 3.5 register headers, especially the corresponding address/offset header for `dcn_3_5_0` and higher-level AMD Display Core register tables.
- Macro consumers likely use AMDGPU/DC register helper conventions such as mask/shift field programming, where names are paired by `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- The repeated indexed blocks (`HUBP0-3`, `HUBPREQ0-3`, `DPP_TOP0-3`, `MPCC0-3`, `MPCC_MCM0-1`) depend on external instance-address mappings; this chunk only supplies bit layout, not base addresses or instance enumeration.
- Hardware behavior is external: some fields are status-only, some are write-one-clear interrupt fields, and some are control fields. This chunk does not encode access permissions or sequencing requirements.

## Risks

- A single incorrect mask/shift silently corrupts MMIO field programming. Risk is highest in dense packed fields such as interrupt masks, HUBPREQ status registers, MALL status bits, SDPIF security nibbles, and MPCC LUT region tables.
- Repeated instance blocks are visually similar. Copy-generation errors between `HUBP0-3`, `HUBPREQ0-3`, `DPP_TOP0-3`, or `MPCC_MCM0/1` could compile cleanly while targeting wrong bit positions or incomplete feature sets.
- Several macro names include doubled suffixes such as `*_MASK_MASK`, which is consistent with fields named `*_MASK` but can confuse ad hoc code generation or string-based tooling that assumes a single `_MASK` suffix.
- The chunk includes write/clear/status interrupt fields but no semantics. Consumers must know whether a field is level, sticky, write-one-clear, mask-enable, or destination-routing from register docs or neighboring driver code.
- The line range cuts through larger generated sequences. Partial visibility can hide required companion fields, especially around `DCPG_INTERRUPT_CONTROL_2` and the truncated `MPCC_MCM1` RAMA table.

## Unresolved Cross-Chunk References

- The preceding chunk likely contains the start of the Azalia controller definitions and may define related `AZCONTROLLER0` fields that mirror the `AZCONTROLLER1` fields seen here.
- `DCPG_INTERRUPT_CONTROL_2` appears mid-family in this chunk and likely continues a domain set from earlier lines; verifying domains 16-21 requires adjacent chunks.
- `HUBPRET0` through `HUBPRET3` are visible here, but only `HUBPRET_READ_LINE_CTRL0` fields are in this slice; any adjacent HUBPRET registers require neighboring chunks.
- `MPCC_MCM1` begins near the end of the range and is incomplete. Later chunks should contain the remaining `MPCC_MCM1` shaper RAMA regions plus any RAMB, 3DLUT, 1DLUT, and memory power fields analogous to `MPCC_MCM0`.
- The file-level report must reconcile these masks with the companion register-address definitions and with consumer code to determine which fields are actively used versus generated-but-unused.
