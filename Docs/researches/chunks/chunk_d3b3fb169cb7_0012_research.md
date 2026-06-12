# Chunk Research: chunk_d3b3fb169cb7_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`  
Line range: 27517-30083

## Scope

This chunk is a generated AMD DCN 3.1.2 register shift/mask header slice. It contains preprocessor `#define` constants and generated register/address-block comments only; there are no C functions, structs, enums, executable statements, or local conditionals in this range.

The slice starts in the tail of the `ABM2_DC_ABM1_LS_SAMPLE_RATE` mask set, completes the rest of the visible ABM2 histogram result fields, covers the full `dce_dc_opp_abm3_dispdec` ABM3 block, covers repeated OPP output-pipe blocks for instances 0 through 3, covers DSCRM, OPP top, DC performance monitor, and ODM0 through ODM3 input blocks, then enters `dce_dc_optc_otg0_dispdec`. It ends inside `OTG0_OTG_DRR_TIMING_INT_STATUS`, after several shift macros and before that register's remaining shift and all mask definitions.

## APIs And Exports

The exported interface is macro-only. Each hardware register field is represented by a bit-position macro and a pre-shifted mask macro using the generated form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros have no linkage, storage, type safety, or access semantics beyond the C preprocessor. They are consumed by AMDGPU Display Core register tables and helper macros that combine register address definitions with shift/mask definitions for MMIO read-modify-write operations, status extraction, interrupt clearing, and polling.

The chunk defines 2,119 `#define` lines across 386 visible register/comment anchors. The constants are only meaningful with the companion DCN 3.1.2 register address headers and the display register accessor framework.

## Register Groups

The opening ABM2 tail contains histogram and luma-statistics fields:

- The first visible lines finish `ABM2_DC_ABM1_LS_SAMPLE_RATE` masks for sample-rate enable/reset/frame-count/initial-count and `ABM1_HGLS_REG_LOCK`.
- `ABM2_DC_ABM1_HG_BIN_*` fields define full-width histogram bin shift-flag and shift-index registers.
- `ABM2_DC_ABM1_HG_RESULT_1` through `ABM2_DC_ABM1_HG_RESULT_24` expose full-width histogram result readback fields.
- `ABM2_DC_ABM1_BL_MASTER_LOCK` exposes the high-bit backlight master lock.

The `dce_dc_opp_abm3_dispdec` block repeats the adaptive backlight management layout for ABM3:

- Backlight PWM level registers cover ambient/user/target/current/final/minimum duty values, each using 17-bit payload masks.
- `ABM3_BL1_PWM_ABM_CNTL`, `BL_UPDATE_SAMPLE_RATE`, and `GRP2_REG_LOCK` define ABM enable, ambient-level selection, automatic current/final duty-cycle update, sample-rate counters, frame-start double-buffer update controls, readback selection, and master-lock bypass.
- `ABM3_DC_ABM1_CNTL`, `IPCSC_COEFF_SEL`, ACE slope/offset/threshold/control registers, and HGLS read-progress registers define ABM processing enable/bypass, color coefficient selection, ambient contrast enhancement tables, and histogram/luma-statistics read-progress/status bits.
- `ABM3_DC_ABM1_LS_*`, `HG_SAMPLE_RATE`, `LS_SAMPLE_RATE`, `HG_BIN_*`, and `HG_RESULT_1` through `HG_RESULT_24` mirror the ABM luma statistics and histogram collection/readback interface.
- `ABM3_DC_ABM1_BL_MASTER_LOCK` closes the ABM3 block with the high-bit master lock field.

The OPP instance blocks repeat for `0` through `3`:

- `DPG*` display pattern generator fields cover enable, mode, dynamic range, bit depth, resolution selectors, field polarity, ramp offsets/increments, active dimensions, two color values per channel, horizontal offset/segment width, and double-buffer pending status.
- `FMT*` formatter fields cover RGB clamp lower/upper bounds, dynamic expansion, source selection, pixel encoding, subsampling mode/order, 4:2:0 phase-lock status/clear, bit-depth truncation, spatial and temporal dithering, random seed values, clamp control, stereo side-by-side override, 4:2:0 memory mode, and 4:2:2 output control.
- `OPPBUF*` output-buffer fields cover format, alpha/keyer controls, clamp bypass and format metadata, 3D view combiner controls, memory power-force settings, and power-state/status fields.
- `OPP_PIPE*` pipe control fields cover output pipe enable, reset, underflow status/clear, and clamp/dynamic-expansion CRC mode.
- `OPP_PIPE_CRC*` fields define CRC enable/mode, CRC source selection, continuous/update/window controls, CRC result select/status, masking, and three CRC result registers.

The DSCRM and OPP top blocks define cross-pipe output controls:

- `DSCRM0`, `DSCRM1`, and `DSCRM2` each expose DSC forward enable, forward source select, and DSC slice-width field definitions.
- `OPP_TOP_CLK_CONTROL` exposes OPP/DSCRM/FMT/ABM clock gate disable and force-on fields plus clock-on status.
- `OPP_ABM_CONTROL` selects ABM data source and destination pipes.

The `DC_PERFMON16` block defines display performance monitor fields:

- Counter control selects events and counted values, enables increment, start/stop/restart behavior, interrupt enables, and counter clock source.
- Counter state fields expose per-counter state values.
- Performance monitor control/state fields cover monitor enable, mode, repeat count, run status, overflow/counter-off interrupts, interrupt mask/type/ack fields, and 64-bit-ish counter value readback split across low/high registers.

The ODM input blocks repeat for `ODM0` through `ODM3`:

- Input global control fields cover enable, memory power mode, memory power force, output selection, stereo select, and memory power state.
- Data source select and data format fields cover segment/source selection, pixel component mapping, pixel expand mode, test pattern data enable, and pixel-per-cycle/bytes-per-pixel/width values.
- Input clock control, memory config, and spare registers expose clock gate disable, memory mode, and full-width spare fields.

The `dce_dc_optc_otg0_dispdec` block begins the first output timing generator:

- Timing geometry registers define horizontal/vertical totals, blanking intervals, sync A start/end/polarity/mode, and horizontal timing division.
- Dynamic refresh and v-total fields define min/max/mid v-total selection, event active periods, set-v-total-min masks, set-v-total-min interrupt status/ack/mask/type, and nominal vsync status/clear.
- Trigger and flow-control fields cover TRIGA/TRIGB source/pipe/polarity/status/edge/frequency/delay/clear, manual trigger bits, force-count-now modes, flow control source/polarity/granularity, and stereo force-next-eye.
- Core OTG state fields cover master enable, enable/immediate disable/disable-point, vertical count increment behavior, blank data color fields, underflow/status/counting flags, frame/VF/HV counters, count reset, force-vsync-next-line, vertical sync control, interlace status/control, stereo status/control, and 3D structure controls.
- Snapshot and interrupt fields cover snapshot trigger/status position/frame readback, general vertical/event interrupt enable/type/status/clear fields, update lock, double-buffer update mode/pending fields, vertical interrupt 0/1/2 position/control, and CRC controls/windows/data/masks.
- Synchronization and global update fields cover static-screen detection, GSL vsync gap measurement/control, master update mode/lock, clock enable/gate/reset/busy status, vstartup/vupdate/vready parameters, global sync status, GSL control/window, vupdate keepout, global update lock controls, manual flow control, and the beginning of DRR timing interrupt status.

## Control Flow

There is no local executable control flow. Runtime behavior is created by code that includes this header and uses these constants in register programming sequences:

1. A caller selects a generated register address and one or more field constants.
2. Helper macros or inline accessors shift values by `__SHIFT`, apply `_MASK`, and write the resulting value to a memory-mapped display register.
3. Status paths read a register, mask and shift the desired field, then branch or poll in driver code outside this header.
4. Interrupt and event paths use the status, clear, ack, mask, type, and enable fields to arm, observe, and acknowledge hardware events.

The visible hardware flows implied by this chunk include ABM luma/histogram collection, backlight PWM update sequencing, OPP formatter and pattern-generator programming, OPP CRC capture, DSC remap forwarding, OPP/ODM clock and memory-power management, performance counter programming, OTG timing generation, trigger handling, global update locking, vertical interrupt handling, CRC diagnostics, global sync/GSL coordination, and DRR event reporting.

## State

This chunk stores no software state. It describes bit layout for hardware-backed state in DCN MMIO registers.

State represented by the fields includes:

- Configuration state: ABM enables and ACE tables, PWM duty-cycle controls, pattern generator mode/dimensions/colors, formatter clamp/dither/pixel-format controls, OPP buffer formats, DSC forwarding, ODM source/data-format selection, OTG timing geometry, trigger routing, GSL windows, update-lock modes, and CRC capture modes.
- Status/readback state: ABM histogram and luma-statistics results, PWM current/final levels, DPG double-buffer pending, OPP pipe underflow, OPPBUF memory power state, DC perfmon state/counter values, ODM memory power state, OTG busy/underflow/count/frame/position/stereo/interlace/snapshot/CRC values, global sync status, GSL gap status, and DRR event status.
- Event and interrupt state: v-total-min events, vsync nominal clear, snapshot interrupts, vertical interrupt 0/1/2 events, vstartup/vupdate/vready events, update-pending bits, and the visible part of DRR timing/v-total-reach event fields.
- Locking and double-buffer state: ABM HGLS/ACE/backlight master locks, PWM group locks, OPP and OTG double-buffer pending/update modes, OTG update/master/global update locks, vupdate keepout, and GSL-mediated update lock behavior.

The macro names sometimes reveal likely access direction, such as `*_STATUS`, `*_PENDING`, `*_BUSY`, `*_CLEAR`, `*_ACK`, `*_MSK`, and `*_EN`, but the header does not encode read-only, write-one-to-clear, sticky, self-clearing, or volatile semantics. Those rules live in hardware documentation and in consuming driver code.

## Dependencies

This file depends on its generated context: include guards, earlier/later chunks, and companion DCN 3.1.2 register address definitions. A shift/mask macro is not independently useful without the corresponding `mm...` register address macro and AMD display register access helpers.

Visible downstream dependency patterns include:

- OPP formatter code, for example `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_opp.h`, consumes `FMT0_*` field names such as dynamic expansion, bit-depth, dither, clamp, pixel-encoding, and subsampling fields through `OPP_SF(...)` style field tables.
- OPTC/OTG code, for example `sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn32/dcn32_optc.h`, consumes `OTG0_*` field names through `SF(...)` tables for timing, vstartup/vupdate/vready, update lock, global control, double-buffer control, and related OTG operations.
- IRQ service code refers to OTG interrupt source IDs and relies on the OTG global-sync and interrupt status fields defined by generated ASIC headers to mask, clear, and inspect hardware events.
- ABM, DPG, OPPBUF, OPP pipe CRC, DSCRM, OPP top, DC perfmon, and ODM consumers are outside this chunk but require the same generated naming and layout consistency.

Hardware dependencies are DCN 3.1.2 display register layout compatibility for the named `dce_dc_opp_*` and `dce_dc_optc_*` address blocks. These constants should not be mixed with another ASIC generation unless the consumer explicitly selects matching register tables.

## Risks And Invariants

- **Boundary incompleteness:** The chunk starts with only mask definitions for `ABM2_DC_ABM1_LS_SAMPLE_RATE`; its shift macros and comment anchor are in the previous chunk. It ends inside `OTG0_OTG_DRR_TIMING_INT_STATUS`, before the remaining DRR shift fields and all masks.
- **Generated-header fragility:** A wrong shift or mask can silently corrupt MMIO programming. Failure modes include bad backlight behavior, incorrect formatter output, bad CRC diagnostics, broken update-lock timing, missed interrupts, or unstable variable-refresh behavior.
- **Repeated-instance drift:** DPG/FMT/OPPBUF/OPP pipe/CRC and ODM blocks repeat across instances. A single divergent macro in one instance can break only that pipe and be hard to spot manually.
- **Status versus control ambiguity:** The macros do not prevent writing status-only fields or reading write-only clear/ack fields. Correct handling of event-clear, ack, interrupt-mask, and status bits must come from the hardware contract.
- **Lock sequencing risk:** ABM locks, PWM group locks, OPP/OTG double-buffer update locks, GSL update controls, and vupdate keepout fields imply ordering constraints. The header exposes bit positions but cannot enforce safe update sequencing.
- **Full-width and high-bit masks:** Many fields use `0xFFFFFFFFL`, `0xFFFF0000L`, or `0x80000000L`. Consumers should preserve 32-bit unsigned register semantics and avoid signed-long assumptions when manipulating masks.
- **Name stability:** Downstream register tables depend on exact generated macro names. Renaming or removing one definition is a compile-time API break; changing values is a runtime hardware-programming change.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the start of `ABM2_DC_ABM1_LS_SAMPLE_RATE`, including its comment anchor and shift macros, plus the earlier ABM2 luma-statistics field groups.
- The next chunk is needed for the rest of `OTG0_OTG_DRR_TIMING_INT_STATUS`, the following DRR registers such as reach range/change/trigger/control, and the rest of the `OTG0` block.
- Companion register address headers for DCN 3.1.2 are outside this slice and are required to map these masks to MMIO offsets.
- The generated register database or script that guarantees parity across OPP and ODM instances is not visible here.
- Driver code that defines the actual ABM, OPP, ODM, OPTC/OTG, IRQ, CRC, and perfmon programming sequences is outside the chunk; this slice only exposes the bit layout those flows consume.
