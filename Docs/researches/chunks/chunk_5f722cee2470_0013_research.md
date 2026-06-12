# Chunk Research: chunk_5f722cee2470_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 30099-32538

## Scope

This chunk is a generated AMD GC 11.5.0 ASIC register field mask header slice. It exports C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit offsets and `REGISTER__FIELD_MASK` bit masks for MMIO register fields. There are no functions, structs, runtime branches, loops, locks, or direct register reads/writes in this line range.

The range begins inside `RLC_PG_DELAY`, continues through a large RLC/RLCV/SMU/IMU register field section, crosses generated address-block markers for `gc_rlcsdec`, `gc_pfvfdec_rlc`, and `gc_pwrdec`, and ends inside `GFX_ICG_GL2A_CTRL`.

## Exported APIs and Macro Families

- The API surface is the macro namespace itself. Consumers combine these masks and shifts with companion register offset/base-index definitions and AMDGPU MMIO helpers to compose, extract, preserve, or test individual hardware fields.
- RLC power-gating and WGP fields include the visible tail of `RLC_PG_DELAY`, `RLC_WGP_STATUS`, `RLC_PG_ALWAYS_ON_WGP_MASK`, `RLC_MAX_PG_WGP`, `RLC_AUTO_PG_CTRL`, `RLC_STATIC_PG_STATUS`, and `RLC_PG_DELAY_3`. These describe WGP work/power state, always-on and max-powered-up WGP masks, automatic power-gating enable/wakeup thresholds, and power/clock-gating delay values.
- RLC SERDES fields include read-index/data registers, broadcast/mask/control/data registers, and busy/read-pending state for center hubs and shader engines.
- RLC GPM, GPR, interrupt, SRM, and semaphore families expose general-purpose data registers, interrupt disable/force/status fields, legacy interrupt change bits, SRM enable/auto-increment/FIFO/address/data/stat/command/abort fields, and four semaphore data registers.
- UTCL1 and translation/error fields include GPM/SPM UTCL1 control registers, busy/stall status, fault/retry/PRT status, translated request error VMID/address fields, and per-thread GPM error registers.
- RLC CGCG/CGLS and timing/counter fields include 3D clock-gating controls, ramp units/delays, PACE interrupt/timer fields, captured GPU clock count and LSB/MSB counters, SPM clock counters, and memory-sleep control.
- RLC-to-interface, CP, and SMU fields include `RLC_R2I_CNTL_*`, `RLC_SMU_CLK_REQ`, CP stat invalidation status/control, SMU response/safe-mode/message/command/argument registers, and RLCV command/safe-mode fields.
- Shader profiling and SPP fields include enable/pause/power optimization, shader-profile and SSF capture enables, per-stage thresholds, inflight read address/data, profile info, global shader ID validity, SPP busy status, PVT level counters/max, stall-state update, PBB info, reset, and SPP CAM address/data/ext address/ext data.
- Doorbell and monitor fields include RLCP doorbell range/control/status/data pairs, XT doorbell range/control/status/data pairs, and CPAXI doorbell monitor control/status/data registers.
- Residency and interrupt-handler state fields include CAC mask control, power/clock/deep-sleep/ULV/PCC/general residency counter control/event/reference registers, GFX IH client control/arbiter/client status fields, and SPM global/SE delay indirect address/data pairs.
- XT core and IMU fields include LX6 control, XT core status/interrupt/fault/reset-vector/reserved registers, XT interrupt vector force/clear/mux controls, and IMU bootload address/size/misc/reset-vector fields.
- The `gc_rlcsdec` block contributes `RLC_GPM_STAT`. The `gc_pfvfdec_rlc` block contributes PF/VF-facing safe mode, SPM sample/MC/interrupt/info registers, CSIB address/length fields, CP scheduler/EOF/spare/PACE interrupt fields, and RLCV spare interrupt fields.
- The `gc_pwrdec` block starts power and clock-gating register definitions: `CGTS_TCC_DISABLE`, SPI/PC/BCI ICG controls, many `CGTT_*_CLK_CTRL` controls for graphics front-end blocks, SQ/TA/TD/GDS/DB/CB/GL2A clock-gating controls, and soft override/perf/stall/hysteresis fields.

## Control Flow and Programming Model

This chunk has no executable control flow. The implied programming model is hardware register programming by code outside this header:

- Register writers use offset macros from companion headers plus these field definitions to build read-modify-write values. Single-bit enable/status/clear fields are tested with masks; multi-bit selectors and counters are shifted into masked positions.
- Power-gating and clock-gating programming is staged around enable bits, delay/hysteresis fields, max/always-on masks, busy/status bits, and soft override fields. Callers must preserve reserved bits and respect hardware sequencing that is not encoded here.
- SERDES, SRM, SPP CAM, SPM delay, and similar indirect/indexed interfaces imply index-or-address selection followed by data access, status polling, or FIFO empty/full checks.
- Interrupt and event fields imply a service flow: mask/disable or force interrupts, observe status/change bits, acknowledge or clear using hardware-specific semantics, then re-enable if appropriate.
- Doorbell ranges and control fields imply setup of address windows and mode/ID filtering before doorbell data/status registers are meaningful.
- Residency counters and GPU clock counters imply enable/capture/read flows, with event/reference counter fields split across related registers.

## State Represented

The macros describe hardware-owned state and bit layout, not C state. Visible state categories include:

- RLC/WGP power state: work pending masks, dynamic/static power status, auto power-gating controls, delay values, always-on WGP masks, and maximum powered WGP limits.
- RLC microcontroller/service state: GPM scratch registers, SRM command FIFO state, semaphores, R2I controls, LX6/XT core status, safe mode, SMU message/command/response/argument state, and IMU bootload/reset settings.
- Fault and memory-translation state: UTCL1 busy/stall bits, fault/retry/PRT detection and IDs, translated request error VMID and address fields, and retry/drop/bypass/invalidate/snoop controls.
- Profiling/debug state: SPP enable and pause state, shader profile stage enables and start/stop conditions, SSF capture and thresholds, PVT counters, profile CAM state, inflight readback, GPU clock counters, and SPM delay/counter registers.
- Interrupt and notification state: GPM, PACE, EOF, spare, RLCV, SPM, IH client, and doorbell status/control fields.
- Power/clock management state: residency counter controls/events/references, CGTS TCC disable state, per-block CGTT/ICG on-delay, off-hysteresis, perf enable, MGLS/soft-stall/soft-override bits, and GL2A client override fields.

## Dependencies and Consumers

This header slice depends only on C preprocessing and the generated AMD ASIC register naming convention. It must be paired with the matching GC 11.5.0 register offset/base-index headers to locate the actual MMIO registers. It also depends on driver-side register access helpers to apply shifts and masks correctly.

Likely consumers are AMDGPU graphics, RLC, power-management, profiling, interrupt, virtualization/PF-VF, SMU, and debug code paths that program GC 11.5.0 hardware. This chunk does not define legal enum values, reset defaults, units for delays or counters, write-one-to-clear behavior, polling timeouts, ownership rules, or power-domain prerequisites.

## Risks

- The range starts in the middle of `RLC_PG_DELAY`: the comment and `POWER_UP_DELAY__SHIFT` are immediately before the requested line range, while the matching `POWER_UP_DELAY_MASK` is inside it. A chunk-only reader can see an incomplete register definition.
- The range ends in the middle of `GFX_ICG_GL2A_CTRL`: masks for `CLIENT5_OVERRIDE` through `CLIENT15_OVERRIDE` continue after line 32538. A chunk-only reader cannot fully reconstruct that register.
- These constants directly define MMIO bit positions. Any wrong mask/shift or signedness mistake around high-bit masks such as `0x80000000L` can alter unrelated hardware fields.
- Many registers mix reserved bits with control/status fields. Callers must avoid writing reserved bits unless a hardware sequence explicitly requires a full-register value.
- Status, clear, force, disable, interrupt, FIFO, busy, and command fields are adjacent to ordinary configuration fields, but this header does not encode which fields are read-only, write-one-to-clear, sticky, self-clearing, or timing-sensitive.
- Repeated register families, especially GPM/SPM UTCL1, RLCP/XT doorbells, residency counters, and CGTT/ICG clock controls, invite copy/paste drift. Consumers should not assume all similarly named fields have identical widths without checking each macro.
- Multi-bit selectors and counters expose only field width and location. Valid values for doorbell modes, shader-profile start/stop conditions, SMU messages/commands, SPM/IH controls, clock-gating overrides, and GL2A clients must come from driver code or hardware documentation.

## Unresolved Cross-Chunk References

- Lines before 30099 define the start of `RLC_PG_DELAY`, earlier dynamic power-gating registers, and the missing `RLC_PG_DELAY__POWER_UP_DELAY__SHIFT`.
- Lines after 32538 complete `GFX_ICG_GL2A_CTRL` and continue into later `CGTT_*` clock-control registers, beginning with `CGTT_CP_CLK_CTRL`.
- Companion GC 11.5.0 offset/base-index headers are needed to bind these field masks to register addresses.
- Driver source outside this generated header is needed to resolve valid enum values, reset values, clear/ack semantics, indirect access order, synchronization requirements, and which blocks own each register in bare-metal versus PF/VF contexts.
