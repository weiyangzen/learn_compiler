# Chunk Research: chunk_e90efdc93497_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 49717-52203

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register-field bit shifts and masks, plus generated comments for register and address-block boundaries. There are no C functions, structs, enums, runtime branches, storage objects, or direct MMIO accesses in this range.

The visible API surface is the generated macro namespace consumed by AMDGPU display code through token-pasted register helpers. The range contains 2,095 `#define` lines. It starts inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4`, after most of that register's fields have already appeared, and ends inside `RDPCSTX1_RDPCSTX_PHY_CNTL1`, before that register's final mask.

## APIs And Register Blocks

### DP_SYM32_ENC3 tail

Lines 49717-50137 finish the HPO DP symbol32 encoder instance 3 mask/shift definitions.

- The chunk begins with the final visible masks for `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4`.
- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL5` through `CONTROL14` define identical GSP packet-control fields: video and idle continuous transmission enables, one-shot trigger controls, trigger position, double-buffer enable and pending state, payload size, SOF reference, deadline-missed and transmission-pending status, and a 16-bit transmission line number.
- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_CONTROL` exposes stream-level SDP enable, GSP0 priority, and CRC16 enable bits.
- Audio and metadata controls include `SDP_AUDIO_CONTROL0/1`, `SDP_METADATA_PACKET_CONTROL`, `SDP_FRAMING`, `SDP_ATP_CONTROL0/1`, and audio mute/status, ASP/ATP/AIP/ACM/ISRC enables, ATP frequency override, metadata double buffering, and line-number scheduling.
- Video-related controls include idle pattern, MSA transmission, VBID compressed-stream flag scheduling, video stream enable/status, panel replay tunneling optimization, CRC control/results/status, and BS symbol-count control/status.
- ALPM controls include sleep/wake line scheduling, request offsets, SDP pending mode, hardware-mode state, current frame/status, start state, wake interrupt scheduling/status, and memory power control.
- The block ends with a full-width `DP_SYM32_ENC_SPARE` field.

### HPO DP link and DPHY instances

Lines 50138-51315 cover four repeated HPO DP link encoder and symbol32 DPHY instance groups.

- `DP_LINK_ENC0` through `DP_LINK_ENC3` each provide link encoder clock enable/on status and a full-width spare field.
- `DP_DPHY_SYM320` through `DP_DPHY_SYM323` each define the same DPHY register shape for instance-specific link PHY programming.
- DPHY control/status fields include enable, reset, precoder enable, mode, lane count, output mode, short TPS2 behavior, start-from-sleep, current mode, rate/SAT update pending status, scheduler status, and CM-mode enable.
- Encryption and scheduling fields include LVP encrypt enable/disable values, SAT update control, six virtual-channel rate controls, six SAT VC slot/source controls, and matching SAT VC status registers.
- eDP and ALPM fields cover eDP mode/security strength, ASSR seeds, ALPM sleep pattern timing, wake lock/LFPS/CDS timing, and minimum sleep-cycle controls.
- Test-pattern support includes per-lane test-pattern and PRBS selections, four PRBS seeds, SQ pulse width, and eleven custom 24-bit pattern registers.
- Error/status fields expose total slot count, rate, duplicate VC stream source, missing ACT, unexpected mode transition, illegal stream symbol, rate counter saturation, counter overflow, cipher error, and early ALPM wake request.
- Symbol counting fields expose LLCP and cycle counters with enable/reset controls.

The HDCP2 address-block comments for link encoder instances 0-3 appear, but this specific chunk does not define HDCP2 fields under those comments.

### DLPC and DPCSSYS CR windows

Lines 51318-51398 cover the DLPC block and four DPCSSYS CR address/data windows.

- `DLPC_ENABLE` defines enable, trigger enable, trigger clear, and trigger status bits for power-up, OTG resync, and DCN ZSC LONO power-up events.
- `DLPC_CURRENT_COUNT`, `DLPC_OPTC_SNAPSHOT`, `DLPC_PWRUP`, `DLPC_OTG_RESYNC`, `DLPC_DCN_ZSC_LONO_PWRUP`, `DLPC_SPARE`, and `DLPC_COUNTER_INIT_VALUE` are full-width value or spare fields.
- `DPCSSYS_CR0` through `DPCSSYS_CR3` each define 16-bit `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA` fields, forming repeated control-register address/data apertures.

### RDPCSTX0 complete visible block

Lines 51399-51984 cover a full visible `dcn_dpcssys_dpcs0_rdpcstx0_dispdec` register-field block.

- `RDPCSTX0_RDPCSTX_CNTL` controls CBUS/SRAM/TX soft resets, CM mode override, lane bit-order reversal, interrupt masking, PLL update request/pending state, request/ack handshaking, per-lane FIFO enables, per-lane MSB packing, FIFO read-start delay/start/enable, VCM packing, and TX soft reset.
- Clock and interrupt registers expose per-lane TX clock enables, clock-on status, PHY reference alternate clock, SRAM/OCLA clock gates and enables, antiglitched config clock gate, FIFO overflow/toggle/error status, clear bits, interrupt masks, and FIFO-disabled status.
- PLL, CR, SRAM, scratch, spare, and conversion registers expose PLL update data, CR address/data, memory power snapshot/disable/force/state, scratch/spare words, CR convert FIFO empty/full state, and PHY encoder type select.
- Pattern, timing, and PHY controls include DPALT spare, pattern detect lane/error control, beacon/data-enable delay programming, PHY reset/APB/test powerdown/ref range/rtune/clock-detect/SRAM status, PHY power-gating and stable status, loopback and test reference clock bits, per-lane TX reset/disable/clock/data/request/ack controls, DPALT disable/4-lane controls, PLL/MPLLB/SSC/divider/calibration settings, drive boost controls, fuse-derived EQ and analog trim fields, RX lock values, scratch registers, generic PHY in/out buses, byte-order changes, and PLL update address/data override registers.

### RDPCSTX1 partial block

Lines 51985-52203 begin `dcn_dpcssys_dpcs0_rdpcstx1_dispdec`. The visible portion mirrors the start of `RDPCSTX0`.

- The chunk includes `RDPCSTX1_RDPCSTX_CNTL`, `RDPCSTX_CLOCK_CNTL`, `RDPCSTX_INTERRUPT_CONTROL`, `RDPCS_TX_PLL_UPDATE_DATA`, `RDPCS_TX_CR_ADDR`, `RDPCS_TX_CR_DATA`, `RDPCS_TX_SRAM_CNTL`, `RDPCSTX_SCRATCH0`, `RDPCSTX_SPARE`, `RDPCSTX_CNTL2`, `RDPCSTX_DPALT_CNTL_SPARE`, `RDPCSTX_PATTERN_DETECT_CTRL`, `RDPCSTX_CNTL4`, `RDPCSTX_PHY_CNTL0`, and most of `RDPCSTX_PHY_CNTL1`.
- `RDPCSTX1_RDPCSTX_PHY_CNTL1__RDPCS_PHY_ANA_PWR_STABLE_MASK` is immediately after the requested range, so the `PHY_CNTL1` field set is incomplete in this chunk.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by source files that include this generated header, pair these `*_SHIFT` and `*_MASK` macros with matching DCN 4.1.0 register offsets, and use AMD display register helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and per-block field-list macros.

The hardware flows represented by the field names include:

- SDP/GSP packet scheduling on HPO DP encoder 3: enable packets, select continuous or one-shot transmission, choose payload sizes, schedule by SOF and line number, and observe pending/deadline-missed/double-buffer status.
- DP stream and low-power sequencing: video stream enable/disable, MSA/VBID scheduling, CRC capture, symbol counting, ALPM sleep/wake requests, ALPM hardware mode, wake interrupts, and encoder memory power.
- HPO DPHY setup: enable/reset DPHY instances, configure mode/lane count/output mode, update virtual-channel rates and SAT slots, configure eDP ASSR/security, program ALPM timing, select test patterns, inspect errors, and count LLCP/cycles.
- RDPCS/RDPCSTX PHY sequencing: reset and clock domains, program FIFO and lane packing, request PLL updates, clear/mask FIFO and DPALT interrupts, program PHY power/reset/loopback/PLL/drive/fuse fields, and inspect ready/stable/status bits.
- DLPC trigger handling: enable counters/triggers, clear trigger status, and read full-width event snapshots.

Ordering constraints, polling loops, write-one-to-clear semantics, self-clearing bits, and side effects are not encoded here; they must come from the consuming driver logic and hardware specification.

## State

This chunk defines immutable compile-time constants. The runtime state represented by those constants includes:

- Configuration state: DP SDP/GSP enables, packet priority, packet line scheduling, audio/metadata/ATP options, video stream and panel replay controls, ALPM scheduling, link encoder clock enables, DPHY mode/lane/output configuration, VC rates/SAT slot allocation, eDP/ASSR parameters, RDPCS reset/clock/FIFO/lane packing/PLL/PHY controls, and DLPC trigger enables.
- Live status state: GSP pending/deadline/double-buffer bits, audio mute status, video stream status, CRC valid/result fields, symbol counts, ALPM current state/frame, DPHY current mode/update pending/scheduler status/errors, RDPCS PLL update pending, clock-on status, FIFO errors/disabled state, PHY stable/ack/clock-detect/SRAM status, and DLPC trigger status.
- Interrupt and clear state: ALPM wake interrupt occurrence/clear, RDPCSTX FIFO/DPALT/register error clear and mask fields, and DLPC trigger clear bits.
- Data/value windows: ATP frequency, CRC results, DPHY VC rates and SAT slots, ASSR and PRBS seeds, test-pattern custom values, DLPC counters/snapshots, CR address/data apertures, scratch/spare words, fuse trims, generic PHY buses, byte-order tables, and PLL override data.

The macros are untyped integer constants, so consumers must pair each field with the correct register instance and must preserve unsigned 32-bit register semantics.

## Dependencies

- Depends on the matching DCN 4.1.0 register offset header for register addresses and base indices.
- Depends on AMDGPU display register helper conventions that token-paste register names and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
- Depends on DCN 4.1.0 HPO DP encoder, DPHY, DLPC, DPCSSYS, and RDPCS/RDPCSTX driver code to impose sequencing, polling, reset, interrupt, and power-management semantics.
- Depends on the generated ASIC register database. The repeated instance patterns (`DP_DPHY_SYM320-323`, `DP_LINK_ENC0-3`, `DPCSSYS_CR0-3`, `RDPCSTX0/1`) should be regenerated from the authoritative hardware source rather than edited manually.
- Depends on adjacent chunks for complete boundary registers: the start of `GSP_CONTROL4` is before this range, and the end of `RDPCSTX1_RDPCSTX_PHY_CNTL1` plus the rest of `RDPCSTX1` follow this range.

## Risks And Invariants

- Boundary incompleteness is material. This chunk starts with only two masks from `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4` and ends before the final `RDPCSTX1_RDPCSTX_PHY_CNTL1` mask, so chunk-local completeness checks will produce false positives unless neighboring chunks are considered.
- Repeated generated blocks create copy/generation risk. `DP_DPHY_SYM320-323` and the visible `RDPCSTX0/1` groups are structurally similar; a single wrong instance prefix or mask value can compile while targeting the wrong link or lane.
- Field names that already contain `MASK` generate symbols ending in `_MASK_MASK`, especially interrupt-mask fields. Consumers and analysis scripts must distinguish the generated suffix from the hardware field name.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require unsigned 32-bit treatment. Signed intermediate arithmetic or ad hoc bit extraction can mis-handle these fields.
- Clear, reset, request, trigger, and update bits likely have side effects that are invisible in this header. Incorrect write ordering can cause stuck pending bits, missed interrupts, broken link training, or PHY/PLL instability.
- Packet and ALPM timing fields are line/frame sensitive. Incorrect GSP, metadata, MSA/VBID, sleep/wake, or wake-interrupt values may fail intermittently rather than producing deterministic compile-time or boot-time errors.
- RDPCS PHY fields affect analog and link behavior, including PLL, boost, fuse, power, reset, and lane controls. Manual changes can produce display link failures that are hard to isolate.

## Unresolved Cross-Chunk References

- The preceding chunk contains the earlier fields of `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4`, including its shift definitions and most masks.
- The following chunk contains `RDPCSTX1_RDPCSTX_PHY_CNTL1__RDPCS_PHY_ANA_PWR_STABLE_MASK` and the rest of the `RDPCSTX1` PHY, fuse, scratch, byte-order, and PLL override definitions.
- Earlier `DP_SYM32_ENC3` SDP payload/control definitions before `GSP_CONTROL4`, and later DP symbol32 encoder instances or other display blocks, are outside this requested range.
- Exact users of these macros, register offsets, access helper tables, hardware sequencing, and ASIC-generation compatibility rules must be resolved in the corresponding DCN 4.1.0 AMDGPU display source files and the matching offset/default headers.
