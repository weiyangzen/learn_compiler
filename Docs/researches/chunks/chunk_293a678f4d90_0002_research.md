# Chunk Research: chunk_293a678f4d90_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h`
Line range: 2942-3866

## Scope

This chunk is the closing slice of the generated GFX9 graphics-core register-default header. It contains only preprocessor constants for reset/default values of GC 9.0 registers and then closes the `_gc_9_0_DEFAULT_HEADER` include guard at line 3866.

The range starts in the tail of the previous `gc_perfsdec` address block with RLC SPM/performance-monitor defaults, then covers complete visible blocks for `gc_utcl2_atcl2pfcntldec`, `gc_utcl2_vml2pldec`, `gc_rlcpdec`, `gc_pwrdec`, `gc_ea_pwrdec`, `gc_utcl2_vmsharedhvdec`, `gc_hypdec`, `gccacind`, `secacind`, `sqind`, and `didtind`. It defines 888 register-default macros: 480 direct MMIO-style `mm..._DEFAULT` macros and 408 indexed-register `ix..._DEFAULT` macros.

There are no functions, structs, enums, inline helpers, declarations, or executable statements in this chunk.

## APIs And Data Defined

- The API surface is a set of C preprocessor constants named `mm<REGISTER>_DEFAULT` and `ix<REGISTER>_DEFAULT`.
- `mm..._DEFAULT` values represent direct GC register reset/default values. Visible families include RLC performance counters, ATC L2 and MC VM L2 counters, RLC control/status/power-gating state, CGTS/CGTT power and clock-throttle controls, VM/IOMMU/ATS registers, hypervisor/IOV command-processor and RLC registers, and SDMA busy/status defaults.
- `ix..._DEFAULT` values represent indirect/indexed register defaults. Visible indexed families include GC CAC weights/accumulators/overrides, SE CAC controls, SQ wave debug state, and DIDT dynamic throttling controls.
- Most performance, status, scratch, counter, address, data, command, interrupt, and accumulator defaults are `0x00000000`.
- Nonzero defaults encode hardware reset policy and are the important values in this range. Examples include `mmRLC_PERFMON_CLK_CNTL_DEFAULT 0x00000001`, `mmRMI_PERF_COUNTER_CNTL_DEFAULT 0x00080240`, `mmRLC_CNTL_DEFAULT 0x00000001`, `mmRLC_MEM_SLP_CNTL_DEFAULT 0x00020200`, `mmRLC_LB_CNTR_MAX_DEFAULT 0xffffffff`, `mmRLC_CGTT_MGCG_OVERRIDE_DEFAULT 0xffffffff`, `mmRLC_CP_SCHEDULERS_DEFAULT 0x58504840`, `mmCGTS_SM_CTRL_REG_DEFAULT 0x00600200`, `mmSQ_POWER_THROTTLE_DEFAULT 0x3fff3fff`, `mmVM_IOMMU_MMIO_CNTRL_1_DEFAULT 0x00000100`, `mmGRBM_GFX_INDEX_SR_DATA_DEFAULT 0xe0000000`, `mmRLC_GPU_IOV_VF_DOORBELL_STATUS_DEFAULT 0x0000ffff`, `ixGC_CAC_CNTL_DEFAULT 0x000001fe`, and the repeated DIDT control defaults such as `0x0000ff00`, `0x00ff00ff`, `0x18800004`, and `0x00fff000`.
- Repeated register families are intentional. For example, `mmCGTS_CU0_*` through `mmCGTS_CU15_*` establish per-compute-unit power defaults, and `ixDIDT_{SQ,DB,TD,TCP,DBR}_*` repeat the same throttling/EDC pattern across graphics sub-blocks.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control structure is the include guard that was opened near the top of the file and is closed by the final `#endif`.

The typical consuming flow is:

1. GFX9 code includes `gc_9_0_default.h` along with matching offset and shift/mask headers.
2. Driver code or generated tables refer to symbolic `*_DEFAULT` macros when comparing, initializing, restoring, or documenting hardware register state.
3. Register access helpers use separate offset macros to read or write MMIO/indirect registers; this header contributes the value to write or expect, not the address.

Any behavioral effect is indirect. A wrong value here can alter initialization, clock/power gating, virtualization/IOV setup, RLC firmware coordination, performance monitoring, CAC accounting, SQ debug state, or DIDT throttling when a consumer writes the macro value into hardware.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware reset/default state for GFX9 GC blocks.
- RLC-related defaults cover safe mode, SMU/RLCV command paths, timers, load balancing, GPU clock capture, GPM threads, power gating, UTCL1 controls, SRM/CSIB state, semaphores, scratch/general registers, and RLC/SMU messages.
- Power/clock defaults cover CGTS compute-unit clock controls, CGTT per-block clock controls, SQ power throttle registers, and EA/UTCL2 clock gating controls.
- VM/hypervisor defaults cover VF framebuffer offsets, MARC base/relocation/length ranges, IOMMU and PCIe ATS controls, command-processor microcode access aliases, GRBM save/restore data, RLC GPU IOV scheduling/status/doorbell fields, and SDMA busy/status fields.
- CAC defaults define coefficient/weight registers, zeroed accumulators, and disabled override values across GC blocks such as BCI, CB, CP, DB, GDS, IA, LDS, PA, PC, SC, SPI, SQ, SX, TA, TCC, TCP, TD, VGT, WD, CU, EA, RMI, UTCL2 ATCL2/router/VML2/walker, and SE.
- SQ indexed defaults expose zeroed wave debug/register state: mode, status, trap status, HW ID, allocations, PC, instruction words, IB debug/status, temporary registers, `M0`, `EXEC`, and interrupt-word fields.
- DIDT defaults encode repeated stall, tuning, auto-release, EDC, delay, overflow, rolling-power-delta, and stall-event-counter state for SQ, DB, TD, TCP, and DBR.

## Dependencies

- This header is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- Address information is not in this file. Consumers need the matching GFX9 offset header, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`, to know where these default values apply.
- Field-level semantics come from the matching shift/mask header, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`.
- Indirect `ix...` defaults depend on index/data access paths for the GC indexed register spaces, not direct MMIO offsets in this header.
- The values appear generated from AMD ASIC register specifications. The generator/source database is not present in this chunk, so the numeric constants should be treated as an external hardware contract rather than locally derived logic.

## Risks And Invariants

- Exact macro spelling is an ABI-like contract for in-tree token-pasting and direct references. Renaming `mm..._DEFAULT` or `ix..._DEFAULT` macros can break compilation even when the value is unchanged.
- Exact numeric fidelity matters. A single changed bit can enable or disable clock gating, power gating, virtualization behavior, performance counters, throttling, or debug state in hardware.
- Repeated families are not necessarily uniform. For example, some `mmCGTS_CU*_TA_SQC_CTRL_REG_DEFAULT` values differ between CUs, and `mmCGTS_CU1_TCPI_CTRL_REG_DEFAULT` differs from most other TCPI defaults. Bulk normalization would be risky.
- All-ones defaults such as `0xffffffff` in RLC power-gating/status masks and all-zero defaults in command/status registers have different meanings; zero should not be assumed to mean "unused."
- Indexed `ix...` constants and direct `mm...` constants share the same suffix convention but are accessed through different register paths. Mixing them in restore/init tables would target the wrong access mechanism.
- The chunk begins after the `gc_perfsdec` block header and ends with the file-level `#endif`; it is not independently meaningful as a standalone header.
- Because this is a generated header, formatting and grouping help preserve auditability against upstream or generated output. Manual edits outside regeneration can create hard-to-detect hardware regressions.

## Unresolved Cross-Chunk References

- The `gc_perfsdec` address-block header and earlier RLC SPM performance defaults are before line 2942, so this chunk only sees the tail of that block.
- The include guard opening, license, and earlier GC 9.0 default blocks are outside this range.
- The matching GFX9 offset and shift/mask headers are required to resolve addresses and bitfields for every macro in this chunk.
- Consumers in `gfx_v9_0.c`, `gfxhub_v1_0.c`, and Vega10 powerplay code determine which of these defaults are actually written, compared, or overridden at runtime.
- Hardware-specific explanations for nonuniform per-CU defaults, CAC weights, RLC scheduler encodings, and DIDT stall patterns are not visible in this generated default header.
