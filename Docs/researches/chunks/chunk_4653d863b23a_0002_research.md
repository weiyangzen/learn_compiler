# Chunk Research: chunk_4653d863b23a_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 2436-4814

## Scope

This chunk is a generated AMD DCN 3.6.0 shift/mask header slice. It contains only C preprocessor constants for hardware register bitfields: `__SHIFT` macros define bit positions and `_MASK` macros define the corresponding field masks. These macros are consumed by AMD display-core register access code when packing, unpacking, enabling, acknowledging, or routing display interrupts and DMCUB/DMU/DCPG control fields.

The requested range has 2,379 lines, including 1,082 `__SHIFT` definitions and 1,095 `_MASK` definitions. The mismatch is expected at chunk boundaries and because comment/address-block lines are included. The opening line is mid-register: it starts inside `DISP_INTERRUPT_STATUS_CONTINUE13`, whose first HUBBUB and DCPG shift definitions are immediately before this chunk.

## APIs

- The public API is the macro namespace itself. Callers include this header and use constants such as `DISP_INTERRUPT_STATUS_CONTINUE17__HUBP0_IHC_FLIP_INTERRUPT_MASK`, `DMU_INTERRUPT_DEST__DMCUB_IHC_GPINT0_INT_DEST_MASK`, `DCPG_INTERRUPT_CONTROL_1__DCPG_POWER_UP_INT_ENABLE_MASK`, or `DMCUB_CNTL__DMCUB_ENABLE_MASK` with local AMD DC helper macros.
- Lines 2436-3024 define the tail of `DISP_INTERRUPT_STATUS_CONTINUE13` and full `DISP_INTERRUPT_STATUS_CONTINUE14` through `DISP_INTERRUPT_STATUS_CONTINUE25` bitfields. These expose status bits for HUBP perfmon/vblank/vline/timeout/flip events, HUBBUB and MMHUBBUB events, DCPG domain power events, OPP/OPTC/OTG/DCCG/DPP/DSC/DIO/AUX/HDCP/HPD/DCIO/AZ/HPO perfmon and error events, DMCUB mailbox/GPINT/timer/fault events, DPIA, DWB/CWB, and continuation-chain bits.
- Lines 2822-2881 define `DC_GPU_TIMER_START_POSITION_*` fields for VREADY, FLIP, V_UPDATE_NO_LOCK, and FLIP_AWAY timer start positions. These are compact per-display fields, usually three bits wide at four-bit spacing for D1-D6 or D1-D8 depending on the event.
- Lines 3025-3914 define `*_INTERRUPT_DEST` routing fields for major display blocks: DCCG, DMU/DMCUB, DCPG domains, MMHUBBUB, WB, DCHUB, DCHUB perf counters, DPP perf counters, MPC, OPP, OPTC, OTG0-OTG5, DIG, I2C/DDC/HPD, DIO/DCIO/HPD, AZ audio, AUX, DSC, and HPO. These macros model interrupt destination selection/status bits for the IH/IHC path.
- Lines 3917-4010 enter address block `dce_dc_dmu_dmu_misc_dispdec` and define DMU miscellaneous controls: pipe disable and DMCUB enable fields, DMU clock gating/status fields, DMCUB-to-SMU interrupt message fields, SMU interrupt control, Z-state/SOC access controls and status, display/SOC clock CGTT delay fields, and ZPR ungate delay.
- Lines 4013-4290 enter address block `dce_dc_dmu_dc_pg_dispdec` and define DCPG power-gating state for domains 0-3, 16-19, and 22-25, plus DCPG interrupt status/control fields and request controls. Domain config fields expose force-on and gate bits; domain status fields expose desired state and PGFSM power status.
- Lines 4292-4814 enter address block `dce_dc_dmu_dmcub_dispdec` and define DMCUB memory region/window fields, DMCUB interrupt enable/ack/status/type fields, external interrupt status/context/ack fields, fault address fields, security and memory QoS controls, inbox/outbox ring base/size/read/write pointers, timer trigger/window fields, scratch registers 0-18, `DMCUB_CNTL`, and the first `DMCUB_GPINT_DATAIN0` field.

## Control Flow

There is no runtime control flow in this chunk. All behavior is compile-time preprocessor substitution from symbolic bitfield names to integer literals.

The structural flow is generated register order. The chunk starts in an interrupt status continuation chain: each `DISP_INTERRUPT_STATUS_CONTINUE*` group has a high-bit `DISP_INTERRUPT_STATUS_CONTINUE<N+1>` field when another status register follows. After status definitions, the file moves to interrupt destination routing macros, then DMU miscellaneous controls, DCPG power-gating controls, and finally DMCUB register fields.

For normal driver usage, control flow lives outside this header: code reads or writes a register through AMD DC register helpers, applies a `_MASK`, and shifts values according to the matching `__SHIFT`. The exact sequencing for enabling interrupts, acknowledging DMCUB events, or polling power-gate status is not visible here.

## State

- The header stores no runtime state. It encodes static bit positions and masks for DCN 3.6.0 display hardware registers.
- Status state represented here includes latched/pending interrupt bits for display pipes, HUBP/HUBBUB/MMHUBBUB, timing generators, audio/AUX/HPD, DSC/HPO, DMCUB mailbox and GPINT events, perfmon counters, error interrupts, warmup events, and chained continuation status.
- Configuration state represented here includes interrupt destination routing bits, interrupt enable/ack/type bits, DMU clock-gating and low-power fields, DCPG domain force/gate/status fields, DMCUB region/window top/base/offset fields, DMCUB security/fault controls, memory QoS, mailbox ring pointers, timers, scratch registers, and DMCUB enable/trace/light-sleep fields.
- Repeated state is encoded in macro names rather than C arrays. Examples include per-domain `DOMAIN*_PG_CONFIG`/`DOMAIN*_PG_STATUS`, per-OTG destination registers `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, per-DSC interrupt fields `DSC0` through `DSC5`, and DMCUB region/window names.

## Dependencies

- These definitions depend on sibling generated offset headers for register addresses. This file gives field layout only; it does not define the MMIO offsets for `DISP_INTERRUPT_STATUS_CONTINUE*`, `DMCUB_CNTL`, `DCPG_INTERRUPT_CONTROL_*`, or other registers.
- Consumers depend on AMD DC register helper macros that combine register offsets with `*_MASK` and `__SHIFT` constants. Those helpers and call sites are outside this chunk.
- The semantic meaning and access rules of each field come from AMD DCN 3.6.0 hardware metadata/documentation. This chunk does not state reset values, read/write permissions, side effects, write-one-to-clear behavior, or required ordering.
- Adjacent chunks are required for complete register groups: `DISP_INTERRUPT_STATUS_CONTINUE13` begins before line 2436, and `DMCUB_GPINT_DATAIN0` is the last complete register in this slice with later DMCUB GPINT/fault/power/debug fields continuing after line 4814.

## Risks

- Manual edits are high risk because these constants directly control hardware bit packing. A wrong shift or mask can route interrupts incorrectly, fail to acknowledge an event, corrupt DMCUB mailbox state, or misprogram power/clock controls.
- Many groups are repetitive and easy to misread. HUBP instances, OTG instances, DCPG domains, DSC instances, and DMCUB inbox/outbox registers differ mostly by suffix and bit position, so copy/paste mistakes may compile cleanly while breaking one hardware instance.
- Some fields occupy sparse or nonuniform positions. For example, continuation bits often use bit 31, perfmon fields may sit at high bit positions, DCPG domain groups skip domain numbers, and DMCUB interrupt bits mix timers, mailbox events, GPINTs, and fault/status signals. Do not infer compact arrays without checking the generated data.
- The header lacks access-mode metadata. A `_MASK` alone does not indicate whether the field is status-only, write-one-to-clear, sticky, destructive-on-read, or safe to modify with read/modify/write.
- Interrupt destination and enable/status/ack macros are closely related but not interchangeable. Using a destination mask in an enable/status/ack register, or vice versa, may target the wrong bit layout despite similar event names.

## Unresolved Cross-Chunk References

- Lines before 2436 contain the beginning of `DISP_INTERRUPT_STATUS_CONTINUE13`, including `HUBBUB_*` and DCPG domain shift macros that pair with masks visible at the start of this chunk.
- Lines after 4814 continue the DMCUB register field set with `DMCUB_GPINT_DATAIN1`, `DMCUB_GPINT_DATAOUT`, undefined-address fault, low-sleep wake interrupt, memory power, debug bus, processor ID, control 2, and additional GPINT data fields.
- Sibling offset/base-index reports are needed to connect these field masks to concrete MMIO addresses.
- Driver source outside this chunk is needed to know which fields are used on active DCN 3.6.0 paths, which interrupts are enabled by default, how continuation status registers are walked, and what ordering is required for DMCUB mailbox, power-gating, and security/fault operations.
