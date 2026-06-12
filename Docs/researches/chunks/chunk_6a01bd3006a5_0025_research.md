# Chunk Research: chunk_6a01bd3006a5_0025

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 59161-61645

## Scope

This chunk is a generated-style DCN 3.0.0 register shift/mask header segment. It contains only preprocessor constants, not executable functions. The exported API surface is the macro namespace used by AMD DC register access helpers to pack, mask, and extract bitfields from memory-mapped display hardware registers.

The chunk starts inside the `MPC_RMU0` region table, then covers full repeated blocks for `MPC_RMU1` and `MPC_RMU2`, DC perfmon instances 28 and 29, the AFMT/VPG/DME6 stream metadata/audio packet registers, HPO top clock control, ABM0 and ABM1, and the beginning of ABM2.

## APIs And Macro Groups

- `MPC_RMU0_*`, `MPC_RMU1_*`, and `MPC_RMU2_*`: mask/shift definitions for MPC RMU shaper LUTs, RAM A/B segmented shaper regions, and 3D LUT read/write paths. Each register field has a paired `__SHIFT` and `_MASK` macro.
- `DC_PERFMON28_*` and `DC_PERFMON29_*`: perf counter and perf monitor control/status fields. These include event select, counter value select, increment mode, run-enable, interrupt enable/status/ack, counter state, counter-off selection, high/low counter value reads, and perfmon clock enable fields.
- `AFMT6_*`: audio formatter masks for HDMI/DP audio packet controls, audio infoframe payload fields, IEC 60958 channel-status fields, audio CRC control/result, ramp/test generation, status, audio source selection, infoframe update, and AFMT memory power state.
- `VPG6_*`: generic packet and video packet generator fields, including indexed packet data bytes, frame/immediate update requests and pending bits for generic packet slots 0-14, generic conflict/lock status, VPG memory power, ISRC indexed data, and MPEG infoframe fields.
- `DME6_*`: display metadata engine control and memory power masks. Fields bind metadata to a HUBP requestor id, enable the metadata engine, select stream type, observe/clear double-buffer state, and control low-power memory state.
- `HPO_TOP_CLOCK_CONTROL`: single HPO top clock gate field, `HPO_HDMISTREAMCLK_G_GATE_DIS`.
- `ABM0_*`, `ABM1_*`, and partial `ABM2_*`: adaptive backlight management and ambient/backlight masks. These cover BL1 PWM levels, PWM ABM control, update sample rate, group register locks, ABM enable/bypass, color-space coefficient selection, ACE slopes/offsets/thresholds, HGLS read progress, histogram/luma stats, histogram result bins, sample-rate controls, and master locks.

## Control Flow

There is no direct control flow in this chunk. The implicit usage flow is driven by register clients that include this header and pair these masks with register addresses from related `*_offset.h` or register-list headers.

Typical flows represented by the fields are:

- RMU shaper/3D LUT programming: select LUT mode, program shaper offsets/scales, write LUT indices/data, choose RAM A or RAM B banks, describe 34 exponential shaper regions in packed two-region registers, and configure 3D LUT mode/read/write controls.
- Perfmon programming: select event and counted value type, enable counter operation, configure start/stop/counter-off behavior, read low/high counter values, and use interrupt status/ack masks.
- AFMT/VPG stream packet programming: write indexed generic/audio/infoframe data, request frame-synchronized or immediate packet updates, and observe pending/conflict/status bits.
- DME metadata update: configure the metadata requestor and stream type, enable the engine, and track/clear double-buffer handoff state.
- ABM programming: set ambient/user/target/current/final PWM levels, enable automatic level/duty updates, lock grouped registers for frame-start update, configure ACE and histogram/luma sampling, and read luma/histogram result registers.

## State Exposed

The macros describe several classes of hardware state:

- Configuration state: LUT modes, RAM bank select, audio layout/channel fields, metadata stream type, ABM enable/bypass, ABM ACE coefficients, thresholds, sample rates, and clock/memory power policy bits.
- Indexed data state: shaper LUT data/index, 3D LUT data/index, VPG generic packet bytes, ISRC packet bytes, MPEG infoframe bytes, audio infoframe/channel-status fields, and histogram result words.
- Synchronization state: double-buffer pending/taken bits in DME, frame/immediate update pending bits in VPG, ABM grouped register locks/update-pending bits, HGLS/ACE locks, and master-lock/ignore-master-lock fields.
- Status/interrupt state: AFMT FIFO overflow and audio-enable-change bits, audio CRC done/result bits, VPG conflict status/clear, DC perfmon counter/perfmon interrupt status and acknowledge fields, and ABM missed-frame/read-progress indicators.

## Dependencies

This header segment depends on consumers following the AMD DC register access convention: macro names encode `<register>__<field>__SHIFT` and `<register>__<field>_MASK`, and caller code combines them with register offsets defined elsewhere. It depends semantically on the matching DCN 3.0.0 address definitions and on helper macros/functions that apply masks and shifts when reading or writing MMIO registers.

The repeated instance prefixes imply dependencies on surrounding register tables:

- `MPC_RMU0/1/2` must align with MPC RMU instance addresses from adjacent chunks/files.
- `DC_PERFMON28/29` must align with their perfmon address blocks: `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec` and `dce_dc_hpo_hpo_dcperfmon_dc_perfmon_dispdec`.
- `AFMT6`, `VPG6`, and `DME6` represent a matched stream/output instance and should be used with the corresponding instance-6 offsets.
- `ABM0/1/2` definitions map to OPP ABM address blocks and must line up with OPP/ABM register addresses and any ABM service code that assumes identical field layouts across instances.

## Risks And Edge Cases

- The chunk begins mid-register group: `MPC_RMU0_SHAPER_RAMB_REGION_2_3` has only trailing masks here, while its comment and shifts start before line 59161. A merged report must stitch this to the previous chunk before treating `MPC_RMU0` coverage as complete.
- The chunk ends mid-`ABM2_DC_ABM1_HGLS_REG_READ_PROGRESS`. Its remaining masks and later ABM2 histogram/luma fields are outside this chunk.
- Many macros repeat identical field names under different instance prefixes. Mechanical edits or generated-regeneration mismatches can silently bind code to the wrong instance while still compiling.
- Several field names include `_MASK_MASK`, for example write-enable mask fields. This is intentional naming from a field named `*_MASK`, but it is easy for scripts or reviewers to misclassify as a duplicate suffix error.
- Several fields are write-one-to-clear or acknowledge-style by naming (`*_ACK`, `*_CLR`, `*_CLEAR`). Consumers must avoid ordinary read-modify-write patterns that accidentally clear status.
- Lock and update-pending fields (`*_REG_LOCK`, `*_UPDATE_PENDING`, `*_DB_PENDING`, `*_DB_TAKEN`) imply frame-synchronized hardware handoff. Incorrect sequencing can cause missed-frame indicators or stale readback even when the bit masks themselves are correct.
- The ABM blocks expose 17-bit PWM levels, 10-bit luma thresholds, 24-bit pixel counts, and full 32-bit histogram bins. Callers must clamp values to field width before shifting.
- Perfmon high/low value reads and `PERFMON_READ_SEL` likely require ordered reads and selected counter lanes outside this header; the macros do not enforce atomicity.

## Unresolved Cross-Chunk References

- Previous chunk: full `MPC_RMU0` shaper control, offsets/scales, RAMA definitions, RAMB start/end definitions, and the beginning of `MPC_RMU0_SHAPER_RAMB_REGION_2_3`.
- Next chunk: completion of `ABM2_DC_ABM1_HGLS_REG_READ_PROGRESS`, the rest of ABM2 histogram/luma/BL master lock definitions, and likely subsequent ABM instances or display blocks.
- Offset definitions are not present in this file segment. Any API-level conclusion about register addresses, block base addresses, or instance counts requires the matching DCN 3.0.0 offset/header chunks.
- Runtime users are outside this chunk. The report cannot confirm which of these fields are actively used by AMD DC code versus generated but unused without cross-referencing consumers.
