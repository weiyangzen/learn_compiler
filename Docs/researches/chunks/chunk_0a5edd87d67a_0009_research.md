# Chunk Research: chunk_0a5edd87d67a_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 20337-22801

## Scope

This chunk is a generated-style AMD GC 12.0.0 register shift/mask header slice. It contains C preprocessor constants only: `#define` entries for register bit-field `__SHIFT` values and matching `_MASK` values. There are no functions, structs, enums, inline helpers, branches, loops, or runtime statements in this range.

The range starts inside the `RLC_SRM_CNTL` register definition, after that register's shift definitions, and ends inside the `GFX_ICG_GL2C_CTRL` mask definitions. It is therefore not a standalone complete register group at either boundary.

## APIs and Register Surfaces

The API exposed by this chunk is the generated macro namespace consumed by AMDGPU GC/RLC/MES/KFD code. Field macros follow the usual shape:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This requested range contains 2,155 `#define` directives: 1,083 visible shift macros and 1,072 visible mask macros. The mismatch is expected from the chunk ending before all masks for `GFX_ICG_GL2C_CTRL` are visible and starting after the shifts for `RLC_SRM_CNTL`.

Major register families visible in this chunk:

- RLC SRM/GPM/UTCL1 controls and status: tail of `RLC_SRM_CNTL`, `RLC_SRM_GPM_COMMAND_STATUS`, SRM indexed address/data windows 0-7, `RLC_SRM_STAT`, GPM/SPM/SRM/LX6 UTCL1 control and translated-request error registers, `RLC_UTCL1_STATUS` and `RLC_UTCL1_STATUS_2`.
- RLC clock and power controls: `RLC_CGCG_CGLS_CTRL_3D`, `RLC_CGCG_RAMP_CTRL_3D`, semaphores, `RLC_MEM_SLP_CNTL`, RLC/SMU safe-mode registers, SMU command/message/argument registers, SRM GPM command/abort, IMU bootload address/size/misc/reset-vector fields.
- RLC SPP/profiling and residency accounting: `RLC_SPP_CTRL`, shader profile enable masks, SSF capture and thresholds, inflight read address/data, profiling info registers, PVT status registers, reset/status/stall/PBB fields, CAC mask, and power/clock/deep-sleep/ULV/PCC/general residency counter controls, event counters, and reference counters.
- Interrupt and status surfaces: GPM interrupt status, RLC spare interrupt fields, GFX IH client control and arbiter/SE/SDMA/other status bitmaps, CP/SPM/SDMA interrupt control/info/status fields in the RLCS decoder block, doorbell monitor/range/control/status/data fields, XT core interrupt vector force/clear/mux fields, and GRBM idle/busy interrupt controls.
- Microcontroller and firmware-facing registers: LX6 control/status/firmware version/status, XT core status/fault/reset/reserved fields, IMU bootload status/id status fields, IMU/RLC message data/control/cntl mailboxes, telemetry, mutex, IMU RAM address/data/cntl windows, KMD log controls, GCR phase data/status, and RLC/IMU status fields.
- Address block `gc_gfx_cpwd_cpwd_rlcsdec`: RLCS exception registers, CGCG request/status, SOC/GFX deep-sleep controls, GFX deep-sleep allow masks, GPM status mirrors, aborted power-down sequence, PG change status/read, semaphores, general 0-16 registers, auxiliary registers, UTCL2 control/busy handshakes, SDMA interrupt handling, graphics memory power controls, SE power controls, and `RLC_RLCS_DEC_END`.
- Address block `gc_gfx_cpwd_cpwd_pfvfdec_rlc`: `RLC_SAFE_MODE`, SPM sample/MC/int status/info controls, CSIB address/length fields, CP scheduler/EOF interrupt controls, and spare interrupt fields.
- Address block `gc_gfx_cpwd_cpwd_pwrdec`: GL2C disable masks and clock-gating/ICG controls for IA, WD, GL2A, CP, CPF, CPC, RLC, GCR, GC CAC, GRBM, EA CPWD, and the beginning of GL2C.

## Control Flow

There is no executable control flow in this chunk. Ordering is textual and generated: register comments group related `__SHIFT` and `_MASK` constants, and address-block comments mark hardware decoder regions.

The implicit consuming flow is:

1. A GC 12.0.0 source file includes this header together with the matching offset header.
2. Driver code names a register field through helper macros or direct constants.
3. A value is shifted by the `__SHIFT` macro and constrained or extracted with the corresponding `_MASK` macro.
4. Hardware behavior occurs only when downstream code uses the computed field value in MMIO reads, writes, or read-modify-write operations.

Because many visible registers are command, interrupt, status, acknowledge, reset, safe-mode, bootload, mailbox, or power-management registers, downstream control flow can be strongly affected by the constants here even though this header itself has no branches.

## State Model

This chunk describes hardware register bit layout, not software-owned state.

- RLC/SRM/GPM/UTCL1 fields model firmware command queues, indexed control/data windows, FIFO status, busy/stall status, translated request errors, XNACK redo timers, invalidate/bypass/drop modes, and snooping/fragment controls.
- Clock-gating and power fields model CGCG/CGLS enablement, ramp divisors, memory sleep controls, safe-mode handshakes, deep-sleep allow masks, busy masks, clock-residency counters, and static/power-gating progress status.
- SPP and profiling fields model shader profiling enablement, capture controls, SSF thresholds, per-WGP/PVT status, stall-state updates, inflight reads, and profiling info registers.
- Interrupt/status fields model GPM legacy interrupts, GFX IH client routing and status, XT core interrupt vectors, CP/SPM/SDMA interrupt control/info/status, doorbell monitor status/data, spare interrupts, and GRBM idle/busy status.
- IMU/RLC mailbox and bootload fields model firmware bootload state, ID-loaded bitmaps for IDs 0-63, IMU voltage-change request/ack/data, message data/control toggle handshakes, telemetry current/voltage/temperature/rail data, mutex acquisition, IMU RAM windows, and RLC/IMU liveness/status bits.
- PWRDEC ICG/clock-control fields model dynamic/register/perfmon overrides, client override bitmaps, soft stall override bits, off hysteresis, on delay, and block-specific clock-gating override controls.

## Dependencies

Direct dependencies are preprocessor-level only:

- Consumers include `gc_12_0_0_sh_mask.h` with `gc_12_0_0_offset.h` to combine field masks/shifts with register offsets.
- Visible in-tree consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `mes_v12_0.c`, `soc24.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, `imu_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, and KFD queue/MQD code under `sources/linux/drivers/gpu/drm/amd/amdkfd/`.
- Macro names must remain synchronized with generated offset/default headers and with AMDGPU helper patterns that token-paste register and field names.
- Field meanings depend on the GC 12.0.0 hardware register database and the runtime code that knows which registers are read-only status, write-one-to-clear, command-triggering, or safe to read-modify-write.

Visible address-block context:

- The chunk continues the earlier `gc_gfx_cpwd_cpwd_rlcdec` block that began before this line range.
- It fully enters `gc_gfx_cpwd_cpwd_rlcsdec` at line 21540.
- It then enters `gc_gfx_cpwd_cpwd_pfvfdec_rlc` at line 22398.
- It enters `gc_gfx_cpwd_cpwd_pwrdec` at line 22504 and remains there through the end of the requested range.

## Risks and Edge Cases

- The range begins at `RLC_SRM_CNTL__SRM_ENABLE_MASK`; the corresponding `RLC_SRM_CNTL` register comment and `__SHIFT` macros are in the previous chunk. Chunk-local validators must not treat the visible masks as orphaned definitions.
- The range ends at `GFX_ICG_GL2C_CTRL__EXECUTE_OVERRIDE_MASK`; remaining masks for the same register continue after line 22801. Chunk-local analysis of GL2C ICG override fields is incomplete.
- Names with fields ending in `MASK` generate macros with repeated `MASK`, such as `*_BUSY_MASK_MASK` or `*_ALLOW_MASK_*_MASK`. This is expected from the hardware field names and should not be normalized away.
- Some comments mark registers without local `#define` lines, for example decoder start/end markers. They still carry address-block structure and should not be mistaken for missing macro generation by themselves.
- Many fields are status, ACK, command, reset, interrupt, mailbox toggle, or safe-mode bits. Incorrect downstream use of the masks can clear interrupts, trigger firmware actions, reset blocks, alter power state, or break bootload/mailbox handshakes.
- Full-width `DATA_MASK` or `RESERVED_MASK` fields are common. A full-width mask does not imply a field is safe to write wholesale; access semantics come from the register's hardware contract.
- Repeated arrays and bitmaps, including SRM index windows 0-7, semaphores 0-3, RLC general registers, bootload ID bits 0-63, message data registers, doorbell data pairs, SDMA busy masks 0-7, and GL2A client overrides, are prone to off-by-one and copy/paste errors in tables.
- Manual edits are high risk because this file is generated and consumers may rely on exact spelling for token pasting even when numeric values appear unchanged.

## Unresolved Cross-Chunk References

- `RLC_SRM_CNTL` begins before line 20337. Its shift definitions and register comment must be merged from the previous chunk for a complete field-pair view.
- Earlier parts of the surrounding `gc_gfx_cpwd_cpwd_rlcdec` address block, including prior RLC GPM/general/interrupt definitions, are outside this range.
- `GFX_ICG_GL2C_CTRL` continues after line 22801 with the remaining masks, and `GFX_ICG_GL2C_CTRL1` begins after the requested range.
- Register offsets, base indices, defaults, and reset values are not present in this `*_sh_mask.h` slice. They must be resolved from companion generated GC 12.0.0 headers.
- Runtime semantics for SRM/GPM command queues, UTCL1/UTCL2 errors and busy handshakes, RLC safe mode, SMU/IMU bootload messaging, GFX IH routing, SDMA interrupts, residency counters, and clock-gating overrides are implemented in other AMDGPU/KFD source files and cannot be proven from this macro-only chunk alone.
