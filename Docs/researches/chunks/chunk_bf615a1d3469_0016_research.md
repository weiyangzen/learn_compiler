# Chunk Research: chunk_bf615a1d3469_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`  
Line range: 37580-40159

## Scope

This chunk is part of a generated AMD GC 11.0.0 register bitfield mask header. It exposes preprocessor constants for register field shifts and masks. There are no C functions, structs, enums, storage objects, include directives, or executable control flow in this range. The public surface is the macro namespace consumed by AMDGPU register access code elsewhere.

The chunk starts inside the `ICG_GL1C_CLK_CTRL` definition: only the trailing mask macros for that register are visible here. It ends inside `HW_LUT_UPDATE_STATUS`: the visible portion includes shifts and masks through `UPDATE_TABLE_4_ERROR_STEP`, but not the table 5 masks.

## APIs And Macro Groups

The API pattern is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives a bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted mask value.
- Full-width data/status registers usually expose a single field at shift `0x0` with mask `0xFFFFFFFFL`.
- Register group comments such as `//RLC_GPU_IOV_CFG_REG1` and `// addressBlock: ...` partition generated hardware address blocks.

Major macro groups visible in this chunk:

- Clock gating and clock override masks for `ICG_GL1C_CLK_CTRL`, `ICG_GL1A_CTRL`, `ICG_CHA_CTRL`, `GUS_ICG_CTRL`, `CGTT_PH_CLK_CTRL0..3`, `GFX_ICG_GL2C_CTRL`, `GFX_ICG_GL2C_CTRL1`, `ICG_LDS_CLK_CTRL`, `ICG_CHC_CLK_CTRL`, and `ICG_CHCG_CLK_CTRL`.
- `gc_hypdec` registers covering graphics pipe priority, GRBM save/restore select/data registers, IOV virtual function enable/config/status registers, RLC timers, doorbell status set/clear, VF masks, hypervisor semaphores, RLC clock controls, PACE interrupt/timer state, RLC/SMU responses, microcode address/data ports, scratch ports, RLC IRAM/DRAM access ports, GL2/GL1/CH pipe steering, user-visible shader/primitive/RB/RMI/TCC/rate configuration, and SDMA0..7 status/busy mirrors.
- `gc_pspdec` registers covering CP/MES/MEC/GFX RS64 debug-memory index address/data ports, PSP debug registers, GRBM security/CAM registers, and an RLC firewall violation address field.
- `gc_gfx_imu_gfx_imudec` registers covering IMU C2P message registers 0..47, access control, MP1/RLC mutexes, RLC command/data/status exchange, GFXOFF and clock/power status, SOC request address/data, VF/QOS control, telemetry, scratch registers, timestamp/GTS offsets, IMU interrupt masks/levels/edges/priorities/status, IH controls, SMUIO VID change control, IMU clock/bypass controls, doorbell/fence controls, RLC throttle/reset/override controls, DPM counters, RLC RAM index/address/data, program counter, core reset/stall/status, power/reset/isolation controls, timer0..2 controls/compare/value registers, fuse control, data RAM access, and GFX IH gasket control.
- `gc_gfx_imu_gfx_imu_pspdec` exposes IMU instruction RAM address/data access macros.
- `gccacind` exposes GC CAC identity/control and many CAC accumulator registers for CP, EA, UTCL2 router/VML2/walker, GDS, GE, PMM, GL2C, PH, SDMA, CHC, GUS, and RLC blocks.
- LUT and counter registers at the end define release/stall/power-break transition pattern tables, fixed pattern performance counters 1..10, and the beginning of `HW_LUT_UPDATE_STATUS`.

## Control Flow

There is no runtime control flow in this header slice. Compile-time consumers combine these constants with register read/modify/write helpers, typically by shifting a value by the `__SHIFT` macro and masking with the corresponding `_MASK` macro. The only ordering implied by the file is declaration order from the register generator and address-block comments; it does not impose execution order.

## State Model

This chunk models hardware register state, not software-owned memory:

- Clock override fields represent software-visible controls for internal clock gating overrides and delay/hysteresis parameters.
- RLC/GPU IOV fields represent virtualization state: VF masks/enables, busy/status words, scheduler block metadata, doorbell status, function IDs, interrupt force/disable/status, and firmware/microcode access windows.
- Pipe steering and user configuration fields describe hardware topology and disable/redundancy state for pipes, shader arrays, RB backends, RMI, TCC, and shader rate.
- IMU fields represent mailbox messages, interrupt controller state, RLC/IMU handshakes, GFXOFF permissions, telemetry FIFO/sample state, SOC access requests, reset/isolation controls, timers, RAM access windows, and fault/status bits.
- CAC accumulator fields are mostly full-width counters or status accumulators for many GC sub-blocks.
- LUT fields encode transition pattern entries for stall/release/power-break state machines, plus fixed-pattern performance counters and LUT update completion/error status.

Because these are raw bit definitions, semantic state transitions are implemented by hardware and by code outside this header.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- Register address constants are not in this chunk; consumers must pair these shift/mask macros with matching register-offset macros from related `gc_11_0_0_offset.h` or equivalent generated headers.
- Common AMDGPU register helper macros and functions outside this file are expected to consume the masks, such as field extraction, field preparation, and MMIO read/write helpers.
- The correctness of every macro depends on the AMD GC 11.0.0 hardware specification and the generator that emitted this header.
- Address-block boundaries (`gc_hypdec`, `gc_pspdec`, `gc_gfx_imu_gfx_imudec`, `gc_gfx_imu_gfx_imu_pspdec`, `gccacind`) imply dependencies on different hardware decode windows, but this chunk does not define those base addresses.

## Risks

- The chunk begins and ends mid-register. A reviewer looking only at this slice can miss the `ICG_GL1C_CLK_CTRL` shifts before line 37580 and the remaining `HW_LUT_UPDATE_STATUS` masks after line 40159.
- Generated macro names are part of the source API. Renaming, deduplicating, or normalizing case such as `Sch_Block_ID`, `Cpl_RESETn`, or `INTR_n` would break consumers that include this header.
- Several groups are arrays expressed as repeated scalar macros (`GFX_IMU_C2PMSG_0..47`, SDMA status 0..7, timer0..2, CAC accumulators, fixed pattern counters). Manual edits risk off-by-one indexing, copied mask errors, or missing registers.
- Many fields are full-width `0xFFFFFFFFL`; using signed integer types or narrower temporaries in consumer code can produce sign/width bugs on extraction or comparison.
- Reserved and TBD fields are exposed as masks. Consumer code should avoid assigning new semantics to them without hardware documentation.
- Some control fields imply write-one or handshake behavior, such as interrupt clear/force/status, reset, mutex, busy, change-toggle/done-toggle, and RAM-valid fields. The header does not encode access direction, side effects, or sequencing requirements.

## Unresolved Cross-Chunk References

- Lines before 37580 contain the missing beginning of `ICG_GL1C_CLK_CTRL`, including its comment and shift definitions for the masks visible at the start of this chunk.
- Lines after 40159 likely contain the remaining `HW_LUT_UPDATE_STATUS` masks for table 5 and possibly following registers. The visible shifts include table 5 fields, but their masks are not present in this chunk.
- Register offsets, base addresses, and access policies are outside this mask header chunk and must be correlated with generated offset/header files and AMDGPU driver code.
- The higher-level flows that program GFX clock gating, RLC IOV scheduling, IMU firmware/mailbox handling, CAC accounting, and LUT update sequencing are not visible here; only their bitfield vocabulary is present.
