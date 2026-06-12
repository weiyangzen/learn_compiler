# Chunk Research: chunk_13ca5715c310_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`
Line range: 9958-11061

## Scope

This chunk is the tail of the generated GC 12.0.0 register-offset header. It contains preprocessor constants only: no functions, structs, enums, executable code, or runtime branch logic are defined in the range.

The slice defines 1,049 `#define` entries: 719 `reg...` MMIO-style register offset names, 330 `ix...` indexed-register names, and 360 companion `_BASE_IDX` macros. It starts mid-family at `regSX_PERFCOUNTER0_LO_BASE_IDX`, because `regSX_PERFCOUNTER0_LO` is on the previous line, and it ends with the final `ixSE_CAC_*` definitions plus the file-closing `#endif`.

## APIs And Data Defined

The public API surface is a set of C macros consumed by AMDGPU register access code and generated register tables:

- Performance counter data registers for shader/texture/cache/render blocks: `regSX_PERFCOUNTER*_LO/HI`, `regTA_PERFCOUNTER*`, `regTD_PERFCOUNTER*`, `regTCP_PERFCOUNTER*`, `regGL1C_PERFCOUNTER*`, `regGL1XC_PERFCOUNTER*`, `regCB_PERFCOUNTER*`, `regDB_PERFCOUNTER*`, `regRMI_PERFCOUNTER*`, `regPA_PH_PERFCOUNTER*`, `regUTCL1_PERFCOUNTER*`, `regGL1A_PERFCOUNTER*`, and `regGL1XA_PERFCOUNTER*`.
- Performance counter selection/control registers in address block `gc_gfx_se_gfx_se_perfsdec` at base `0x36000`, including `regGE2_SE_PERFCOUNTER*_SELECT`, `regGRBMH_PERFCOUNTER*_SELECT`, `regPA_SU_*`, `regPA_SC_*`, `regSPI_*`, `regPC_*`, `regSQ_*`, `regSQG_*`, `regSX_*`, `regTA_*`, `regTD_*`, `regTCP_*`, `regGL1C/GL1XC_*`, `regCB_*`, `regDB_*`, `regRMI_*`, `regPA_PH_*`, `regUTCL1_*`, `regGL1A_*`, and `regGL1XA_*`.
- SQ thread-trace register offsets: `regSQ_THREAD_TRACE_BUF*_SIZE`, `BASE_LO`, `BASE_HI`, `CTRL`, `MASK`, `TOKEN_MASK`, `WPTR`, `HALT`, restore/status counters, draw/marker counters, dropped counter, and finish debug.
- Power/clock-gating controls in `gc_gfx_se_gfx_se_pwrdec`, `gc_gfx_se_gfx_sc_pwrdec`, and `gc_gfx_se_gfx_se_gl1_pwrdec`, including `regGFX_ICG_*`, `regCGTT_*`, `regICG_*`, `regSQ_*_CLK_CTRL`, `regDB_CGTT_CLK_CTRL_0`, and GL1/GL1X MGCG override controls.
- Hardware configuration/remap/security registers in `gc_gfx_se_gfx_se_hypdec`, `gc_gfx_se_gfx_se_grbmh_hypdec`, `gc_gfx_se_gfx_se_grbm_hypdec`, and `gc_gfx_se_gfx_se_utcl1_pspdec`: `regGL1_PIPE_STEER`, `regGC_USER_SHADER_ARRAY_CONFIG`, shader array/unit-disable aliases, RB/RMI redundancy, shader-rate config aliases, WGP/RB/GRBM shader-array remap controls, and `regUTCL1_SECURITY`.
- Indexed CAC registers in `cpwd_gccacind`: `ixGC_CAC_ID`, `ixGC_CAC_CNTL`, accumulator slots for CP/EA/UTCL2/GE/PMM/SDMA/CHC/RLC/GRBM/GL2C, LUT/status registers, and fixed-pattern perf counters.
- Indexed RTAVFS generic registers `ixRTAVFS_REG0` through `ixRTAVFS_REG194` in `rtavfs_rtavfs_ind_reg_blk`.
- Debug/SQ indexed registers: `ixPACKER_CONTROL` in `dbgu_gfx_ports_blk`, SQ wave debug/status/allocation/trap/scratch/HW ID/scheduler/cycle/PC/TTMP/M0/EXEC registers in `gfx_se_sqind`, and `ixSE_CAC_ID` plus `ixSE_CAC_CNTL` in `gfx_se_secacind`.

All visible `reg..._BASE_IDX` constants in this range have value `1`. The visible `ix...` indexed-register constants do not have companion `_BASE_IDX` macros in this slice.

## Control Flow

There is no executable control flow in this chunk. The macros participate in control flow indirectly when driver code selects a register symbol, computes an offset with AMDGPU register access helpers, and performs MMIO or indexed-register reads/writes.

Typical consumer flow is:

1. A GC 12.0.0 implementation includes this generated offset header and related mask/default headers.
2. Code refers to an address macro such as `regSQ_THREAD_TRACE_CTRL` or indexed macro such as `ixSQ_WAVE_STATUS`.
3. Register helper macros/functions combine the offset and base index, or route an `ix...` index through the appropriate indirect access path.
4. Hardware state is read, written, or captured for debug/performance tooling.

The chunk itself does not enforce ordering between performance-counter select registers and counter data registers. Consumers must know when to program selector/control registers, when to sample counters, and how to pair `*_LO` and `*_HI` reads.

## State And Data Effects

The file has no mutable local state. Its constants describe hardware-visible state:

- `*_PERFCOUNTER*_LO/HI` macros identify counter data registers whose contents change as the GPU runs.
- `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `*_CTRL`, `*_FILTER`, and related macros identify configuration registers that choose events, filtering, sampling behavior, or counter enablement.
- SQ thread-trace macros identify trace buffer base/size, write pointer, halt, status, and accounting registers.
- Clock-gating and power-control macros identify state that can affect functional blocks such as SPI, PC, VGT, PA, SQ/SQG, SX, TA/TD/TCP, CB, DB, RMI, GL1/GL1X, UTCL1, GRBMH, and SE CAC.
- Harvesting/remap/configuration macros identify shader-array, WGP, RB, RMI, GL1 pipe steering, and security state.
- `ixSQ_WAVE_*` and related indexed registers expose per-wave execution/debug state, including active/idle state, mode/status, allocations, instruction-buffer state, exception flags, trap control, scratch base, hardware IDs, shader cycles, PC, TTMP registers, M0, and EXEC.

Incorrect constants here do not corrupt CPU memory directly, but they can cause consumers to touch the wrong GPU register, misconfigure power/performance/debug state, or read misleading diagnostic data.

## Dependencies

- This header depends on C preprocessor inclusion. It provides macro names and literal offsets only; it has no include statements in this slice.
- `reg...` constants pair with `_BASE_IDX` constants used by AMDGPU register accessor macros to select the correct register aperture/base. In this chunk every visible base index is `1`.
- `ix...` constants depend on indirect-address accessors for their address block, for example CAC, RTAVFS, DBGU, SQ indexed wave state, or SE CAC access paths.
- Field interpretation is outside this file. Consumers need the matching GC 12.0.0 `*_sh_mask.h` and default headers to pack/unpack fields and understand reset values.
- A repository search shows direct use of at least `ixSQ_WAVE_STATUS` by GC implementation code such as `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, through `wave_read_ind(...)`. Many other macros in this chunk may be referenced indirectly through generated tables or token-pasting helpers rather than direct literal references.
- Similar symbol families exist in adjacent GC versions (`gc_11_*`, `gc_12_1_0`, and older GC offset headers), but these values are ASIC-specific and should not be assumed interchangeable.

## Risks And Invariants

- Numeric fidelity is the main invariant. These are hardware contract constants; a one-value drift can silently read or write an unrelated register.
- Macro spelling is part of the API. Register helpers, generated tables, and token-pasting patterns can depend on exact names such as `_BASE_IDX`, `_SELECT1`, `_LO`, and `_HI`.
- Paired low/high counter and address registers must remain paired. Consumers reading 64-bit counters or programming 64-bit trace addresses depend on exact `*_LO`/`*_HI` adjacency and naming.
- Repeated instance families must preserve numbering and gaps. This chunk includes regular series such as SQ/SQG counters, RTAVFS `REG0`-`REG194`, TTMP `0`-`15`, and multiple per-block perf counter selectors, but it also includes intentional holes and aliases.
- Some different macro names intentionally share the same offset, for example `regGRBMH_CP_PERFMON_CNTL` and `regCP_PERFMON_CNTL_1` at `0x3808`, `regGRBMH_GC_USER_SA_UNIT_DISABLE` and `regGC_USER_SA_UNIT_DISABLE_1` at `0x5b92`, and `regGC_USER_SHADER_RATE_CONFIG` and `regGC_USER_SHADER_RATE_CONFIG_1` at `0x5b97`. Deduplication by value would lose semantic names.
- Chunk-local validation is limited because the range starts mid-register group and spans multiple generated address blocks. Completeness checks must account for lines outside this chunk.
- Manual edits are risky because this file appears generated from AMD ASIC register data. Local changes can diverge from matching mask/default headers and from other GC-generation register maps.

## Unresolved Cross-Chunk References

- The line immediately before this range defines `regSX_PERFCOUNTER0_LO`; this chunk begins with only its `_BASE_IDX` companion.
- Earlier chunks contain the beginning of the performance-counter data-register region, including SQ/SQG counters and the address-block context before `regSX_PERFCOUNTER0_LO`.
- Field masks and shifts for every register named here are outside this file, in the matching GC 12.0.0 mask header.
- Default/reset values for these registers are outside this file, in the matching GC 12.0.0 default header.
- Consumer-specific sequencing for performance counters, SQ thread trace, power gating, harvesting/remap, security, RTAVFS, and SQ wave debug access is outside this chunk.
- The file-level include guard opens before this range; only the closing `#endif` is visible at the end of the chunk.
