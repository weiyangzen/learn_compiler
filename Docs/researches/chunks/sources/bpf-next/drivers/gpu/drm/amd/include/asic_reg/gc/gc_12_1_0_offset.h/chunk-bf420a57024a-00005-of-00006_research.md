## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`

This chunk is a generated register-offset map for AMD `gc_12_1_0` graphics IP. It does not implement logic; it defines symbolic MMIO/indirect-register addresses and `*_BASE_IDX` selectors that driver code uses to program hardware without hardcoding numeric offsets.

- Purpose: provide compile-time names for register addresses across multiple GC sub-blocks. The visible chunk covers `WGS` compute/workgroup scheduling, `GL1` cache/control, `SE_CAC`/`DIDT` power-activity control, per-block performance counters, clock/power gating, VM/L2/UTCL2 address-translation registers, and `SQ` wave debug indirect indices.
- Important symbols/configuration:
  - `regWGS_COMPUTE_*`: compute dispatch/program state such as shader program address (`PGM_LO/HI`), resources (`PGM_RSRC1/2/3`), VMID, per-SE thread management, relaunch, dispatch packet/scratch base, and `USER_DATA_0..15`.
  - `regWGS_*` block: WGS microcontroller / RS64 / suspend-resume / local aperture / interrupt / scratch / metadata registers. Several pairs are low/high 64-bit halves.
  - `regGL1*`, `regGL1C*`, `regGL1XC*`: GL1 arbitration, burst control, credits, compression, UTCL0, and status registers.
  - `regSE_CAC_*`, `regDIDT_*`: shader-engine current/power aggregation and throttling weights/status, likely used by power-management and thermal-control paths.
  - `reg*_PERFCOUNTER*_LO/HI`, `reg*_SELECT`, `reg*_CFG`: counter result registers and matching selector/configuration registers for many blocks (`GE2_SE`, `GRBMH`, `PA_SU`, `PA_SC`, `SPI`, `PC`, `SQ`, `SQG`, `SX`, `TA`, `TD`, `TCP`, `GL1C`, `CB`, `DB`, `RMI`, `UTCL1`, `WGS`, etc.).
  - `regSQ_THREAD_TRACE_*`: thread-trace buffer base/size/control/status registers for shader tracing.
  - `regGCVM_*`, `regGCMC_*`, `regGCUTCL2_*`, `regGC_ATC_*`, `regGC_L2TLB_*`: GPU virtual-memory, L2 TLB/cache, invalidate engines, context page-table bases/ranges, fault controls/status, ATS/IOMMU, and perf counters.
  - `ixSQ_*`: indirect SQ debug/wave-state indices for reading per-wave status, PC, TTMPs, scratch base, exceptions, and allocation state.
- Dependencies: this header is only useful with code that performs register reads/writes and with companion headers that define bitfields/masks for these registers. The `addressBlock` comments and `base address` annotations show the hardware block partitioning the rest of the driver must honor.
- Integration role: this file is part of the hardware ABI layer between `amdgpu` source and GC 12.1.0 silicon. Any scheduling, VM, profiling, tracing, debug, or power-management code for this ASIC generation will reference these names rather than raw constants.
- Risks:
  - Same numeric offset can have multiple aliases with different semantic names, e.g. `regWGS_COMPUTE_DESTINATION_EN_SE0` and `regWGS_COMPUTE_STATIC_THREAD_MGMT_SE0`, or `regWGS_DC_BASE_LO` and `regWGS_MDBASE_LO`; callers must choose the name matching context.
  - The file is ASIC-version-specific; reusing it against another GC revision would silently target wrong registers.
  - `BASE_IDX` differs (`0` vs `1`) across blocks, so mixing addressing domains is an easy source of bugs.
  - No bit layout is present here, so misuse is easy unless paired with the correct mask/shift definitions.
  - Large repetitive VM context/invalidation ranges (`CONTEXT0..15`, `ENG0..17`) invite off-by-one and copy/paste errors in consumers.
- Study notes:
  - Read this file by register family, not linearly.
  - Treat `*_LO`/`*_HI` pairs as 64-bit values.
  - Pair performance result registers with their matching `SELECT`/`CFG` blocks elsewhere in the same header.
  - The `GCVM` region is the densest part of this chunk: it models page-table roots, valid ranges, fault reporting, and invalidation handshakes for many contexts/engines.
  - The trailing `ixSQ_*` entries are not normal MMIO offsets; they are SQ indirect index values for wave inspection/debug flows.
