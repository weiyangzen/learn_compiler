# Chunk Research: chunk_b4f9e058c17c_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`
Line range: 4922-7413

## Scope

This chunk is a generated AMD GC 9.4.2 register-offset header slice. It contains preprocessor constants only: no functions, structs, enums, include directives, local conditionals, or executable statements.

The range starts inside the `gc_rlcpdec` address block after its block comment and early RLC registers appeared in the previous chunk. It ends inside the `gccacind` indexed-register block after `ixGC_CAC_WEIGHT_SPI_1`; the rest of the CAC weight/accumulator indexed registers continue in the next chunk.

Lines 4922-7413 contain 1,212 register or indexed-register constants:

- 1,192 `reg*` offset symbols with matching `<register>_BASE_IDX` companions.
- 20 `ixGC_CAC_*` indexed-register symbols without `_BASE_IDX` companions.
- 250 visible `_BASE_IDX` values are `1`; 942 visible `_BASE_IDX` values are `0`.

## APIs And Data Defined

The exported API surface is a large set of C preprocessor symbols used by AMDGPU register-access macros:

- `reg<REGISTER>` symbols define generated MMIO register offsets, for example `regRLC_INT_STAT 0x4c18`, `regSPI_SHADER_PGM_RSRC3_PS 0x0c07`, `regSQ_CONFIG 0x0300`, `regVM_CONTEXT0_CNTL 0x0880`, and `regMC_VM_XGMI_GPUIOV_ENABLE 0x5abd`.
- `reg<REGISTER>_BASE_IDX` symbols select the base segment used by SOC15 address construction. Most GC, shader, VM, and cache-control blocks use base index `0`; RLC, performance-counter leaf blocks, and VM shared hypervisor registers use base index `1`.
- `ixGC_CAC_*` symbols define offsets for the `gccacind` indexed CAC register space beginning at base address `0x0`; they are not paired with `_BASE_IDX` because indexed-register access paths use an index/data mechanism rather than direct `BASE(...) + reg...` addressing.

Representative visible symbols include `regRLC_GPM_THREAD_ENABLE`, `regRLC_SPM_MC_CNTL`, `regRMI_GENERAL_STATUS`, `regSPI_COMPUTE_QUEUE_RESET`, `regCOMPUTE_PGM_LO`, `regSQ_THREAD_TRACE_STATUS`, `regTCP_INVALIDATE`, `regATC_L2_CNTL`, `regVM_L2_PROTECTION_FAULT_STATUS`, `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32`, `regMC_VM_FB_SIZE_OFFSET_VF15`, `regMC_VM_HOST_MAPPING`, and `ixGC_CAC_CNTL`.

## Address Blocks Covered

The opening inherited `gc_rlcpdec` portion covers 168 RLC offsets, all with `_BASE_IDX 1`. It includes RLC interrupt/status/control registers, load-balancing and power-gating controls, GPU and reference clock counters, GPM thread control and scratch/general registers, SERDES read/write controls, SPM interrupt and memory controls, SRM command/address/data/index windows, clear-state buffer addresses, CP scheduler control, UTCL1/UTCL2 error/status/prewalker controls, semaphores, DSM/EDC controls, and spare interrupt registers. The first visible symbol is `regRLC_INT_STAT`; the block itself began in the previous chunk.

`gc_rmi_rmidec` starts at line 5260, base address `0x9e00`, and defines 27 direct-register offsets with `_BASE_IDX 0`. It covers RMI general controls/status, subblock status, crossbar and arbiter configuration, demux control, UTCL1 controls/status, UTC unit config, TCIW formatter controls, scoreboard address/data/invalidate/status registers, XNACK/misc debug controls, clock control, and spare registers.

`gc_shdec` starts at line 5318, base address `0xb000`, and is the largest visible direct shader block with 256 offsets using `_BASE_IDX 0`. It covers SPI shader program resources for PS/VS/GS/ES/HS/LS and NGG variants, PS input/output address and control registers, shader resource ring sizes, compute dispatch scratch and queue controls, compute thread/dispatch/tg controls, compute shader program address/resource/user-data registers, trap and debug controls, dispatch tunnel controls, static-thread management, and duplicated `COMPUTE_USER_DATA_*`/`COMPUTE_TMPRING_SIZE_*` families through `regCOMPUTE_NOWHERE`.

`gc_shsdec` starts at line 5834, base address `0x9000`, and defines 70 offsets with `_BASE_IDX 0`. It covers shader/SPI debug and trap state visible through the shader sequencer side: `SX_DEBUG_1`, shader/compute private base registers, GPR resource controls, scratch base, trap address and config registers, shader and compute trap screens, exception/priority controls, LDS memory control, TBA/TMA controls, round-robin controls, and P1 trap-screen bounds.

`gc_spipdec` starts at line 5978, base address `0xc700`, and defines 54 offsets with `_BASE_IDX 0`. It covers SPI arbiter priorities and burst controls, debug controls, shader poll controls, compute and graphics input controls, BARYC sample controls, resource reserve controls, clock/debug status registers, `SPI_SHADER_*_CHKSUM` registers, per-pipeline priority controls, barrier and late-alloc controls, and arbiter control/status registers.

`gc_sqdec` starts at line 6090, base address `0x8c00`, and defines 153 offsets with `_BASE_IDX 0`. It covers SQ configuration/status, indirect/indexed debug windows, perf counter controls/data, thread trace control/token/mask/status and data registers, SQG control/debug/perf counters, shader arbitration controls, command/control registers, SQC instruction/data cache controls and invalidation, error/status registers, trap control/status, message-status windows, and UTCL1 request/debug/status registers.

`gc_tcdec` starts at line 6400, base address `0xac00`, and defines 54 offsets with `_BASE_IDX 0`. It covers TCP/TCC/TCI/TCA cache invalidation, memory-power/light-sleep controls, probe/debug-index/data windows, hash and attribution controls, cache policy, performance-counter controls, ECC/EDC controls and counters, TC op/debug status, and invalidation-combine control.

`gc_tcpdec` starts at line 6512, base address `0xca80`, and defines 22 offsets with `_BASE_IDX 0`. It covers TCP watchpoint address/control/status registers, cache RAM and probe windows, status/debug controls, clock-gating controls, and TCP performance-counter low/high/control/filter registers.

`gc_tpdec` starts at line 6560, base address `0x9400`, and defines 13 offsets with `_BASE_IDX 0`. It covers texture data/address block status and debug/performance registers, texture cache controls, clock gating, memory power, and EDC counters.

The UTCL2/ATC/L2TLB blocks from lines 6590-6687 define small translation/cache control and performance-counter groups:

- `gc_utcl2_atcl2dec`, base `0xa000`, 20 offsets with `_BASE_IDX 0`, including ATC L2 controls, cache data windows, status, memory power, clock-gating, VMID translation assist, and MM group real-time class controls.
- `gc_utcl2_atcl2pfcntldec`, base `0x37500`, 3 performance-counter config/control offsets with `_BASE_IDX 1`.
- `gc_utcl2_atcl2pfcntrdec`, base `0x35400`, 2 counter result offsets with `_BASE_IDX 1`.
- `gc_utcl2_l2tlbdec`, base `0xa640`, 5 L2 TLB status and VMID translation assist response offsets with `_BASE_IDX 0`.
- `gc_utcl2_l2tlbpldec`, base `0x37570`, 5 L2TLB performance-counter config/control offsets with `_BASE_IDX 1`.
- `gc_utcl2_l2tlbprdec`, base `0x35460`, 2 L2TLB performance-counter result offsets with `_BASE_IDX 1`.

The VM L2 blocks from lines 6688-7211 cover page-walk cache, protection-fault, context, and performance-counter register locations:

- `gc_utcl2_vml2pfdec`, base `0xa100`, 40 offsets with `_BASE_IDX 0`, including `VM_L2_CNTL*`, `VM_L2_STATUS`, dummy-page fault controls, protection-fault controls/status/address/defaults, context1 identity aperture registers, bank-selection overrides, parity/ECC controls, memory power, clock-gating, and UTCL2 EDC config.
- `gc_utcl2_vml2pldec`, base `0x37530`, 9 VM L2 performance-counter config/filter/control offsets with `_BASE_IDX 1`.
- `gc_utcl2_vml2prdec`, base `0x35420`, 2 VM L2 performance-counter result offsets with `_BASE_IDX 1`.
- `gc_utcl2_vml2vcdec`, base `0xa200`, 203 VM-context offsets with `_BASE_IDX 0`, spanning `VM_CONTEXT0_CNTL` through context 15 page-table base/start/end address low/high registers, plus context page-table base high halves and page-table end high halves.

The VM shared blocks from lines 7212-7389 cover virtualization, PCIe ATS, framebuffer aperture, and shared VM state:

- `gc_utcl2_vmsharedhvdec`, base `0x3ea00`, 59 offsets with `_BASE_IDX 1`, including per-VF framebuffer size/offset registers for VF0-VF15, MARC base/relocation/length low/high registers, PCIe ATS control for PF and VF0-VF15, shared active function ID, and XGMI GPU IOV enable.
- `gc_utcl2_vmsharedpfdec`, base `0xa590`, 17 offsets with `_BASE_IDX 0`, including framebuffer offset, system aperture default address, VM steering, virtual reset request, memory power, cacheable DRAM range/control, APT control, local HBM range/lock control, UTCL2 clock control, XGMI local-framebuffer controls, and host mapping.
- `gc_utcl2_vmsharedvcdec`, base `0xa600`, 8 offsets with `_BASE_IDX 0`, including framebuffer location base/top, AGP top/bottom/base, system aperture low/high addresses, and MX L1 TLB control.

`gccacind` starts at line 7392, base address `0x0`, and only the first 20 indexed CAC symbols are visible in this chunk. They cover CAC control/override selection/value and early CAC weight registers for BCI, CB, CP, DB, GDS, IA, LDS, PA, PC, SC, and SPI0/SPI1. The CAC family continues in the next chunk beginning with `ixGC_CAC_WEIGHT_SPI_2`.

## Control Flow

There is no local control flow. The chunk affects runtime only through compile-time macro expansion in other AMDGPU source files.

The normal consumer flow is:

1. GC 9.4.2-specific code includes this offset header and its companion shift/mask header.
2. A register helper such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, or an indirect-register helper token-pastes the symbolic register name into `reg<name>` and, for direct registers, `reg<name>_BASE_IDX`.
3. Base-segment tables and the offset constant are combined into a hardware address.
4. Separate mask/shift constants and driver sequencing decide which bits are read, written, polled, or preserved.

The `ixGC_CAC_*` entries follow a different flow: consumers write or read an indexed CAC register through an index/data or table-driven configuration path instead of direct MMIO base-plus-offset addressing.

## State And Data Effects

This chunk owns no mutable software state. Its constants are compile-time data that route driver reads/writes toward hardware state.

The hardware state reachable through these offsets includes RLC firmware/control state, GPM/SPM/SRM state, clock and power-gating controls, shader program and compute queue configuration, shader trap/debug state, SQ/SQC caches and thread trace state, texture/cache performance counters, UTCL2/ATC/TLB translation state, VM L2 fault and context state, PCIe ATS and SR-IOV VF aperture state, XGMI/host mapping state, and CAC power-accounting state.

The strict state contract is the pair between each `reg*` offset and its `_BASE_IDX`. A correct numeric offset with the wrong base index can target a different register segment. This is especially visible in this chunk because direct GC register blocks mostly use base index `0`, while RLC and several performance-counter/result and VM shared-hypervisor blocks use base index `1`.

Repeated register families are also semantic state. The VM-context block contains regular context 0-15 address tables; the VM shared-hypervisor block contains regular VF0-VF15 tables. Consumers may rely on arithmetic spacing such as `regVM_CONTEXT1_CNTL - regVM_CONTEXT0_CNTL` or on generated register lists, so the relative ordering is part of the effective ABI.

## Dependencies

- The file-level include guard, earlier GC register blocks, and the start of `gc_rlcpdec` are outside this chunk.
- Field meanings and bit-level access require `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`; this offset chunk only supplies register locations.
- Address construction depends on SOC15 base tables and helper macros in AMDGPU register-access code. This chunk provides base-index numbers but not the base-address array or the helper implementations.
- Runtime safety depends on block-specific programming sequences in consumers. For example, RLC safe-mode, shader trap programming, cache invalidation, VM protection-fault clearing, ATS enablement, and VF aperture programming require ordering constraints not represented in this header.
- The `ixGC_CAC_*` symbols depend on an indexed GC CAC access path and on power-management or telemetry code that knows the meaning of CAC weight and accumulator indices.
- Similar register names exist in neighboring GC revisions. This header is the GC 9.4.2 map and should not be mixed with another ASIC revision's shift/mask or offset header without checking numeric differences.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Manual edits to names, offsets, or `_BASE_IDX` values can compile cleanly while sending MMIO to the wrong hardware register.
- The chunk begins mid-address-block. A local reader does not see the `gc_rlcpdec` comment, base address `0x3b000`, or early RLC registers such as `regRLC_CNTL`, `regRLC_STAT`, and `regRLC_SAFE_MODE`.
- The chunk ends mid-`gccacind`. Only the early CAC control/weight indices through `ixGC_CAC_WEIGHT_SPI_1` are visible here; later weight and accumulator indices are in the next chunk.
- `_BASE_IDX` values are not uniform. The RLC block, perf-counter leaf blocks, and VM shared-hypervisor block use `1`, while most direct shader/cache/VM blocks use `0`. Treating all offsets as one base segment would be wrong.
- Offset gaps are expected in generated hardware maps and are not by themselves missing definitions; many gaps likely correspond to reserved, absent, or separately indexed registers.
- Repeated context and VF register families are easy to damage by hand. An off-by-one context, VF suffix, or address half can corrupt page tables, aperture boundaries, or virtualization state.
- Many targets are sensitive controls rather than passive status registers: RLC firmware state, CP scheduling, shader queues, trap/debug controls, cache invalidation, VM protection-fault controls, ATS controls, and XGMI/IOV registers can affect hangs, isolation, recovery, or data visibility if programmed incorrectly.
- Indexed CAC symbols lack `_BASE_IDX` companions by design. Adding direct-register assumptions to them would misroute access.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `gc_rlcpdec`, its base-address comment, and early RLC offsets precede line 4922. This chunk begins at `regRLC_INT_STAT`.
- Previous chunk: file prologue/include guard and earlier GC address blocks are outside this range, so this slice is not independently compilable.
- Next chunk: `gccacind` continues immediately after line 7413 with `ixGC_CAC_WEIGHT_SPI_2`, additional CAC weight registers, and CAC accumulator indices.
- Companion mask/shift definitions for all `reg*` and `ix*` names are outside this file chunk, primarily in the matching GC 9.4.2 shift/mask header.
- Runtime consumers and required ordering for RLC, shader, cache, VM, virtualization, ATS, XGMI, and CAC programming are not visible in this generated offset slice.
- Absolute MMIO addresses cannot be fully resolved from this chunk alone because the SOC15 base tables and indexed-register access mechanisms are external.
