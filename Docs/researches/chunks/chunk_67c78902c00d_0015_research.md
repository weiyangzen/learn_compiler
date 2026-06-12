# Chunk Research: chunk_67c78902c00d_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`  
Line range: 34949-37514

## Scope

This chunk is a generated AMD GC 11.0.3 register shift/mask header segment. It contains C preprocessor constants only: no functions, structs, enums, storage, includes, or executable statements are defined in this range.

The range starts at `GDS_PERFCOUNTER1_SELECT1` after the preceding `GDS_PERFCOUNTER0_SELECT1` definition and ends at the `RLC_CLK_COUNT_STAT` register comment, before that register's field macros.

Major register groups visible in this chunk:

- Performance counter selector and filter registers for `GDS`, `TA`, `TD`, `TCP`, `GL2C`, `GL2A`, `GL1C`, `CHC`, `CHCG`, `CB`, `DB`, `RLC`, `RMI`, `GCR`, `PA_PH`, `UTCL1`, `GL1A`, `GL1H`, `CHA`, and `GUS`.
- RLC streaming performance monitor registers: ring base/size/pointers, mux select access, accumulator RAM/control/status/mode/threshold/sample count, pause/status, clock counts, RSPM request/return, command/ack, and spare fields.
- Clock and voltage-related blocks under `gc_gdfll_gdfll_dec`, `gc_gdfll_se_gdfll_dec`, `gc_grtavfs_grtavfs_dec`, `gc_grtavfs_se_grtavfs_dec`, and `gc_grtavfsdec`.
- Hypervisor and GPU IOV-facing registers under `gc_hypdec`: VF enable/config/status, SDMA status/busy status, RLCV timers, doorbell status, masks, semaphores, busy/clock controls, scheduler controls, interrupt status/force/clear/disable, ucode access, scratch access, GPM/SRM/PACE/LX6 memory windows, and GTS offsets.
- Pipe steering and user-visible fuse/configuration registers: `GL2_PIPE_STEER_*`, `GL1_PIPE_STEER`, `CH_PIPE_STEER`, `GC_USER_*`, and `CGTS_USER_TCC_DISABLE`.
- Command processor hypervisor registers under `gc_cphypdec`: PFP/ME/MEC ucode address/data/checksum, CP RAM access, instruction-cache base/control/op-control, MES/MEC/RS64 memory base and bounds.
- GRBM hypervisor registers under `gc_grbm_hypdec`: indexed SR select/data, queue control SR data, IH cookie pointer, and SE remapping.
- GC VM shared hypervisor framebuffer size/offset registers for `VF0` through `VF15`.
- RLC core registers under `gc_rlcdec`: control, version, status, timestamps, GPM timers, legacy interrupt status/clear, interrupt status, MGCG control, jump-table restore, delay, GPU clock capture/count, ucode flags, thread reset/cache invalidate, CP DMA completion, and clock count control.

## APIs And Macro Surface

The exposed API is the generated macro naming contract used by AMDGPU register access code:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the shifted bit mask.

Consumers normally pair these macros with address definitions from sibling GC 11.0.3 register offset headers, then use AMDGPU register helpers or direct MMIO read/modify/write code. This chunk does not provide type safety or helper functions; the macro names themselves are the ABI-like surface.

Common field patterns:

- Perf counter selectors use `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, and `PERF_MODE*` fields. Most selector fields use 10-bit event IDs and high-nibble mode fields.
- Filter/control registers expose enable/select masks, including `CB_PERFCOUNTER_FILTER` fields for operation, format, clear, MRT, sample count, and fragment count filtering.
- RLC SPM fields expose ring-buffer programming, mux select addressing/data, accumulator start/reset/rearm strobes, mode bits, status flags, RSPM request/return payloads, and command acknowledgement.
- GRTAVFS/GDFLL fields expose target frequency/voltage, request/valid bits, read/write control/status, PSM count/sample controls, clock mux controls, and EDC hysteresis status.
- GPU IOV/hypervisor fields expose VF enable/count, context size/location/offset, scheduler block, active function ID, VM/SDMA busy/status bitmaps, doorbell status set/clear, interrupt routing, ucode checksums/data windows, semaphores, and scratch/data windows.
- CP hypervisor fields expose ucode RAM address/data windows, instruction/data cache base address components, VMID/cache policy/execute-disable controls, invalidate/prime operations, and memory bounds.
- RLC timer/control fields expose enable, auto-rearm, interrupt-clear, status, enable-sync, and auto-rearm-sync bits.

## Control Flow

There is no direct control flow in this header chunk. All sequencing is implied by register semantics and implemented in external driver code.

The visible fields imply several external programming flows:

- Performance monitoring code selects events and modes, optionally applies CB filters, configures RLC SPM ring/mux/accumulator state, starts or rearms sampling, then polls status/ack/done fields and reads ring or data RAM windows.
- RTAVFS/GRTAVFS access code writes an internal register address/data pair, asserts read or write enable, then polls write-ack or read-data-valid status.
- GPU virtualization code enables VFs, configures context regions, checks VM/SDMA busy state, updates doorbell and interrupt masks, and uses scheduler/active-function fields to coordinate VF/PF behavior.
- CP/RLC firmware-loading or validation code writes ucode address/data windows, reads checksums, configures cache base/bounds, invalidates or primes instruction caches, and waits for completion status bits.
- RLC timer code programs timer intervals, enables timers, clears interrupts, and observes timer status/sync bits.
- Pipe steering and user configuration code applies hardware topology, redundancy, disabled unit, shader rate, and framebuffer partition information.

## State Represented

This chunk maps many classes of GPU hardware state:

- Selector state: performance event IDs, counter modes, perf modes, filter selectors, and mux selectors.
- Buffer state: SPM ring base, size, write/read pointers, segment thresholds, segment sizes, and data RAM addresses/data.
- Control strobes: reset/start/rearm/sample, pause, command, request, read/write enable, reset override, timer interrupt clear, cache invalidate/prime, and clock sample/reset/run.
- Status and synchronization: done, busy, overflow, armed, sequence in progress, FIFO empty, FSM state, ack, command done, valid, timer status, enable sync, auto-rearm sync, doorbell status, interrupt pending, and SDMA/VM busy bitmaps.
- Virtualization state: VF enable count, context sizing/offset, active function ID, VF framebuffer size/offset for 16 VFs, VF/PF indexed register selection, semaphores, and IOV interrupt controls.
- Firmware/memory access state: ucode address/data/checksum windows, CP RAM read/write addresses, instruction/data cache base and bound registers, RLC/GPM/SRM/PACE/LX6 memory address/data windows, scratch address/data, and GTS offset registers.
- Hardware topology state: GL2/GL1/CH pipe-to-channel steering, shader array and primitive availability, RB/RMI redundancy, backend/TCC disable masks, SE remapping, and shader rate configuration.
- Clock/power/performance state: GFX/ref clock counters, GPU clock capture/count, RLC busy/clock controls, MGCG control, RTAVFS target frequency/voltage, GDFLL EDC hysteresis, and PSM sampling.

## Dependencies

Correct use of these macros depends on:

- Matching GC 11.0.3 register address definitions, typically in sibling generated offset/header files for the same ASIC block.
- AMDGPU MMIO helper macros and generated register tables that expect this exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming scheme.
- Hardware specification semantics for read-only, write-only, write-one-to-clear, self-clearing, and latched status fields. This header exposes bit layout only, not access policy.
- Adjacent chunks of this same file for incomplete boundary registers and for comparing repeated generated blocks.
- Higher-level AMDGPU subsystems for performance monitoring, RLC firmware/control, CP firmware/cache management, virtualization, GFX topology setup, and AVFS/clock management.

## Risks

- The chunk starts after `GDS_PERFCOUNTER0_SELECT1`; only `GDS_PERFCOUNTER1_SELECT1` through `GDS_PERFCOUNTER3_SELECT1` are visible here. A merged report needs the previous chunk for the complete GDS perfcounter sequence.
- The chunk ends at the `RLC_CLK_COUNT_STAT` comment. Its field macros are outside this range, so the RLC clock-count status definition is incomplete here.
- Many repeated perfcounter selector blocks differ only slightly. For example, some counters have only `PERF_SEL`/`PERF_MODE`, while others include `PERF_SEL1`, `CNTR_MODE`, or `SELECT1` companion fields. Consumers must not assume all instances have identical fields.
- Full-width masks such as `0xFFFFFFFFL` are common for address/data/status payloads. Incorrectly treating all such registers as writable data can corrupt status, command, or memory-window state.
- Several fields are likely strobes or acknowledgements, such as SPM start/rearm/reset bits, RTAVFS read/write enables, cache invalidate/prime, and timer interrupt clear. The header does not say whether these are self-clearing, write-one-to-clear, or level-sensitive.
- `RLC_SPM_ACCUM_CTRL__StrobeStartSpm__SHIFT` is `0x4` while its mask is `0x000000F0L`, covering four bits. That may encode multiple start lanes or a generated field width, but a consumer expecting a single strobe bit would be wrong.
- Some status masks are wider than their singular field names suggest, such as `RLC_SPM_STATUS__SE_RSPM_IO_BUSY_MASK` covering bits 4-11. These likely represent per-instance bitmaps and require external semantic confirmation.
- CP/MES aliases such as `CP_MES_IC_BASE_*` and `CP_MES_MIBASE_*`, or `CP_MES_DC_BASE_*` and `CP_MES_MDBASE_*`, share similar bit layouts. Consumers must choose the correct register address alias for the firmware generation and engine being programmed.
- Virtualization and hypervisor-facing registers can affect PF/VF isolation, doorbells, interrupts, and per-VF framebuffer windows. Bitfield correctness is security-sensitive, but this generated mask header cannot validate policy.

## Unresolved Cross-Chunk References

- Previous chunk: needed for `GDS_PERFCOUNTER0_SELECT1` and any preceding GDS perfcounter selector definitions to understand the full GDS perfmon block.
- Previous broader file context: needed to compare these `*_PERFCOUNTER*` blocks with earlier instances and to identify whether any selector layout differences are intentional hardware variation or generator artifacts.
- Next chunk: needed for all `RLC_CLK_COUNT_STAT` shifts and masks, since this chunk contains only the register comment at line 37514.
- Adjacent RLC chunks: needed to complete the clock-count control/status workflow and any later RLC doorbell or RLCG fields following `RLC_CLK_COUNT_STAT`.
- External consumers: needed to determine access semantics for SPM accumulators, RTAVFS internal-register transactions, CP cache operations, timer interrupt clear bits, VF/doorbell controls, and full-width status/data windows.
