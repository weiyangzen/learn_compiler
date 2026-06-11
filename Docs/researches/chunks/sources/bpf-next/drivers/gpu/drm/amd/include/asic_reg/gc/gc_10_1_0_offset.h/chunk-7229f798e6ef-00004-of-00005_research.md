## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`

This chunk is a generated-style AMDGPU ASIC register offset header for the GC 10.1.0 graphics IP block. It contains only preprocessor constants mapping register symbolic names to MMIO/register offsets plus paired `_BASE_IDX` constants, almost all set to `1`.

Purpose: provide compile-time register identifiers used by AMDGPU driver code when programming or reading GC hardware registers. The visible range covers geometry/streamout, shader/thread-trace, GDS, MES, GUS/GL1/CH/GL2 cache fabric blocks, performance counter data/select registers, RLC control/status/debug/power-management registers, and the beginning of power/clock-gating register definitions.

Important visible symbols/configuration:
- Geometry and draw setup: `mmVGT_*`, `mmGE_*`, `mmWD_*`, `mmIA_MULTI_VGT_PARAM_PIPED`.
- Shader/thread trace/cache controls: `mmSQ_THREAD_TRACE_USERDATA_*`, `mmSQC_CACHES`, `mmSPI_CONFIG_CNTL*_REMAP`.
- GDS atomics and resource control: `mmGDS_*`.
- MES control/debug registers in `gc_cprs64dec`: `mmCP_MES_*`, including program counters, trap/debug CSR-like registers, doorbell controls, GP registers, and perf count control.
- Memory/cache/fabric blocks: `mmGUS_*`, `mmGL1*`, `mmCH*`, `mmGL2*`.
- Performance counter data block `gc_perfddec`: many `*_PERFCOUNTER*_LO/HI` registers for CP, GRBM, GE, PA, SPI, SQ, SX, GDS, TA/TD/TCP, GL1/GL2, CB/DB, RLC/RMI/GCR/UTCL1, etc.
- Performance counter select/control block `gc_perfsdec`: matching `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, mode, filter, SPM, and perfmon control registers.
- RLC blocks: `mmRLC_*`, `mmRLC_RLCS_*`, `mmRLC_SPP_*`, `mmRLC_SPM_*`, `mmRLC_PACE_*`, `mmRLC_SRM_*`, covering microcode control, safe mode, SMU messaging, timers, clock counts, power gating, SPM/SQTT, shader profiling, and debug/status.
- Power block begins at `gc_pwrdec`: `mmCGTS_*`, `mmCGTT_*`, and per-SA/WGP/CU/SIMD clock/power controls.

Dependencies are implicit rather than included in this chunk: consumers must know how AMDGPU register access macros combine these offset constants with base-index/address-space tables. This file itself has no functions, types, includes, or executable logic in the visible region.

Integration role: this is ABI/binary-tooling-relevant hardware metadata. Driver code, debug tooling, perf tooling, and firmware-adjacent paths can use these stable symbolic names instead of hard-coded numeric offsets. The `// addressBlock` comments preserve hardware block grouping and base addresses, useful for tracing register ownership.

Risks:
- Wrong offsets would directly target the wrong hardware register; this can break GPU init, power management, perf collection, or debugging.
- Some aliases share offsets, e.g. `mmCP_MES_INTR_ROUTINE_START` and `mmCP_MES_MTVEC_LO` at `0x2801`, and `mmRLC_GPM_STAT` / `mmRLC_RLCS_GPM_STAT` at `0x4e6e`; consumers must treat these as intentional hardware aliases, not duplicate-definition mistakes.
- This chunk starts and ends mid-file, so header guards, includes, licensing, and later register definitions are not visible.
- The repeated `_BASE_IDX 1` values are part of register-address calculation; changing them mechanically would be unsafe.

Study notes: read this as a register map, not hand-written logic. The address-block comments are the main structure. Pair data registers such as `*_LO/HI` with their corresponding select/config registers in later/nearby perf blocks. For compiler or binary-tooling research, the key point is symbolic-to-numeric lowering: higher-level AMDGPU code likely expands these constants into MMIO packet/register accesses.
