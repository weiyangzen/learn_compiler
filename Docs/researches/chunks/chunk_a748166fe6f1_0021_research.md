# Chunk Research: chunk_a748166fe6f1_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 44329-46547

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 shift/mask header. It contains data-only C preprocessor definitions for register field positions and masks used by AMD display hardware support code. The range has no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The slice starts inside the `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_30_31` field group, continues through MPCC gamut remap and a large MPC block, then covers two DC performance monitor instances, AFMT/VPG/DME/HPO/DP stream fields, four repeated ABM instances, a small DPIA RBBMIF status block, and ends at the `AZCONTROLLER1_CORB_READ_POINTER` mask group.

## APIs And Data Defined

- The visible API surface is 2,219 `#define` directives: 1,109 `__SHIFT` macros and 1,110 `MASK` macros. The one-extra mask count is because the first visible field group begins after its matching shift macro in the previous chunk.
- Macro names follow the generated `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` convention. Consumers combine these names with token-pasting register helpers and companion address macros.
- `__SHIFT` constants provide bit offsets such as `0x0`, `0xc`, `0x10`, `0x1f`; `MASK` constants provide field masks such as `0x00000001L`, `0x0000FFFFL`, `0xFFFF0000L`, and `0xFFFFFFFFL`.
- The chunk defines remaining `MPCC_OGAM3` RAMB region 30/31 masks, region 32/33 shifts/masks, gamut remap coefficient format/mode, and A/B color-matrix coefficient fields.
- The MPC block defines clock gating/test clock selection, soft reset bits for MPCC/SFR/SFT/MPC, CRC control/source/result fields, bypass background color fields, host read rate control, DPP and MPC pending status bits, vupdate lock set bits for instances 0-3, DWB mux selection, output mux/rate/flow-control fields for `MPC_OUT0` through `MPC_OUT3`, denorm clamp fields, and output CSC coefficient fields for all four outputs.
- `DC_PERFMON22` and `DC_PERFMON23` each expose counter control, counter state, performance monitor control, interrupt status/ack fields, counter-value low/high fields, and read selector fields.
- `AFMT5` defines audio formatter packet controls, audio packet/sample controls, IEC 60958 channel status fields, ramp and CRC fields, audio source select, and AFMT memory power controls.
- `VPG9` defines generic packet access/control/update, GSP frame and immediate-update timing fields, memory power controls, ISRC packet access/control, and MPEG info packet fields.
- `DME9` defines metadata engine control and memory low-power/default-state fields.
- `HPO_TOP` defines HPO clock-control, clock-enable, clock-ramp, PHY mux, stream encoder mux, and hardware I/O enable fields.
- `DP_STREAM_MAPPER_CONTROL0` through `CONTROL3` define DP stream link-target and link-enable fields.
- `ABM0` through `ABM3` repeat the same adaptive backlight management schema: BL1 PWM levels/duty-cycle controls, PWM ABM control and update sample rate, group-two lock/update fields, ABM enable/bypass, IPCSC coefficient select, ACE offset/slope and threshold fields, ACE missed-frame status/clear fields, histogram/luma/read-progress controls, luma statistics, sampling controls, histogram bin shift/index fields, 24 histogram result registers, and BL master lock.
- `DPIA_MU_RBBMIF_*` defines timeout delay/hold/disable and invalid-access status/type/address/clear fields.
- `AZCONTROLLER1_CORB_WRITE_POINTER` and `AZCONTROLLER1_CORB_READ_POINTER` define the first visible command output ring buffer pointer fields for the following Azalia/HDA controller block.

## Control Flow

There is no runtime control flow in this header chunk. The effective consumer flow is compile-time:

1. DCN 3.5 support files include `dcn_3_5_0_offset.h` for register addresses and this `dcn_3_5_0_sh_mask.h` for field layouts.
2. Register helper macros paste register and field identifiers into the generated `__SHIFT` and `MASK` macro names.
3. Driver code uses the shift and mask constants in read/modify/write sequences against 32-bit MMIO registers.
4. Hardware side effects then occur in the display controller, audio formatter, packet generator, metadata engine, HPO/DP mapper, ABM, DPIA RBBMIF, or Azalia controller blocks.

The ordering of definitions is generated register-map ordering, not executable ordering. Repeated instance groups such as `MPC_OUT0`-`MPC_OUT3`, `DC_PERFMON22`/`23`, and `ABM0`-`ABM3` are still important because consumers and reviewers use the repeated shape to detect generation drift.

## State And Data Effects

- The chunk itself has no mutable software state and performs no hardware access.
- Its constants define how driver code interprets and updates hardware register state for DCN 3.5 display processing and auxiliary blocks.
- MPC-related fields can affect or observe muxing, flow control, update-pending state, soft reset, CRC capture, CSC/gamut-remap coefficients, denorm clamp limits, bypass background color, and DWB routing.
- PERFMON fields describe counter enable/run modes, event selection, counted value type, counter state selection, interrupt status/ack, and low/high counter readback.
- AFMT/VPG/DME/HPO/DP fields describe audio/video packet generation, metadata path control, clock/power gating, stream routing, and memory power state.
- ABM fields describe adaptive backlight state: user/ambient/target/current levels, final/minimum duty cycle, automatic update behavior, frame-start double-buffering locks, ACE parameters, luma statistics, histogram readback, and missed-frame status/clear bits.
- DPIA RBBMIF fields expose timeout and invalid MMIO access state, including status-clear semantics implied by `RBBMIF_INVALID_ACCESS_STATUS_CLEAR`.
- The final Azalia CORB fields describe command ring write/read pointers and read pointer reset state; subsequent controller controls continue outside the chunk.

## Dependencies

- Direct DCN 3.5 consumers include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`.
- Those same consumers include the companion `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk supplies field shifts/masks only, not register addresses.
- The macros are generated hardware ABI data. Their semantic meaning depends on the DCN 3.5 register database, hardware programming guide, and the register helper macros used throughout AMD display code.
- Value enumerations, reset values, access permissions, and write-one-to-clear behavior are not encoded here. They must be inferred from field names, hardware docs, or consuming code.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error would compile cleanly but target the wrong hardware field.
- Shift/mask pairs must remain synchronized. The chunk boundary splits the `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_30_31` group, so local pair-count checks need to account for the missing first shift definition.
- Token spelling is part of the API. Register helper macros depend on exact generated names, including instance prefixes like `MPC_OUT3`, `DC_PERFMON23`, `ABM2`, `VPG9`, and `AZCONTROLLER1`.
- Repeated blocks must stay structurally identical where the hardware instances are identical. Drift across `ABM0`-`ABM3`, `MPC_OUT0`-`MPC_OUT3`, or the two PERFMON instances is high risk because it may only break one instance.
- High-bit masks such as `0x80000000L` are common for locks, acks, clear bits, and status bits. Consumers must keep them in unsigned/bitwise contexts and avoid signed comparisons.
- Full-register masks like `0xFFFFFFFFL` are intentional for luma sums, histogram results, packet payloads, and counter low values; they should not be treated as malformed subfield masks.
- Fields named `*_LOCK`, `*_UPDATE_PENDING`, `*_CLEAR`, `*_ACK`, `*_STATUS`, and `*_RESET` have hardware sequencing implications that are not enforced by this header.
- Manual edits to this file are risky because the file is generated and shared across low-level display, interrupt, resource, and DMUB code paths.

## Unresolved Cross-Chunk References

- Lines before 44329 contain the earlier `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_30_31__MPCC_OGAM_RAMB_EXP_REGION30_LUT_OFFSET__SHIFT` macro and previous MPCC OGAM region definitions.
- Lines after 46547 continue the `AZCONTROLLER1` Azalia/HDA controller field block, including CORB control/status/size, RIRB base/pointer/control/status/size, immediate command/response registers, DMA position buffer fields, endpoint immediate-command fields, and later global capability definitions.
- Runtime call paths that program these fields are outside this generated header chunk; this report identifies field layout data but not every MMIO write sequence.
- Absolute register offsets, block base addresses, per-instance register lists, and macro expansion helpers are outside this chunk and must be resolved through the companion offset header and DCN 3.5 resource/IRQ/DMUB source files.
- Hardware reset defaults, valid enum values, read/write permissions, sticky status behavior, and required polling/locking sequences are unresolved from this chunk alone.
