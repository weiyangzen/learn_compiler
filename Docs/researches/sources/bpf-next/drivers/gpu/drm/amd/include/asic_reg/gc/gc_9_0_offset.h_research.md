# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h/chunk-8446d9ca8991-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h/chunk-8446d9ca8991-00002-of-00003_research.md` |
| 3 | 524288-766150 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h/chunk-8446d9ca8991-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8446d9ca8991-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`

Partial C header defining AMD GFX9 graphics-core MMIO register offsets. The visible chunk is almost entirely preprocessor constants: each register has an `mm...` address macro plus a companion `..._BASE_IDX`, usually `0`. It is protected by `_gc_9_0_OFFSET_HEADER` and carries an MIT-style AMD copyright/license block.

Important visible register groups are organized by comments naming hardware address blocks and base addresses, including `gc_grbmdec`, `gc_cpdec`, `gc_padec`, `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`, `gc_utcl2_*`, `gc_tcdec`, `gc_shdec`, and `gc_cppdec`. These cover graphics register block manager (`GRBM_*`), command processor (`CP_*`), primitive assembly/VGT/PA, shader queue and shader processor interfaces (`SQ_*`, `SPI_*`), texture/cache units (`TCP`, `TCC`, `TCA`), VM/L2 translation registers (`VM_*`, `ATC_L2_*`, `MC_VM_*`), shader program/user-data registers, compute dispatch state, and ring-buffer/doorbell control.

There are no functions, structs, includes, or executable logic in this chunk. Dependencies are implicit: driver code includes this header to get symbolic names for raw register offsets, likely paired with separate mask/shift headers and register access helpers elsewhere. The `_BASE_IDX` macros appear to encode which MMIO base aperture/index a register belongs to; in this visible section all are `0`.

Integration role is ABI/binary-tooling relevant because these numeric constants map software register writes/reads to hardware-defined offsets. Examples include `mmCP_RB_BASE`, `mmCP_RB_WPTR`, `mmVM_CONTEXT*_PAGE_TABLE_*`, `mmCOMPUTE_PGM_LO/HI`, and `mmSPI_SHADER_PGM_*`; incorrect values would affect GPU initialization, command submission, VM programming, shader dispatch, debugging, or fault handling.

Notable risks: many aliases intentionally share the same offset, such as `mmCP_RB0_RPTR` and `mmCP_RB_RPTR`, or the many `mmSQ_*` instruction/debug decode names mapped to `0x037f`. Consumers must treat duplicate values as hardware aliases, not necessarily mistakes. The chunk ends mid-definition at `#define mmCP_ME`, so the full header continues beyond the provided view; no conclusions should be drawn about later CPP/CP registers or the closing include guard from this chunk alone.

Study notes: read this as a generated hardware register map, not hand-written driver behavior. The address-block comments give useful landmarks, while the `mm` prefix identifies MMIO register symbols used by AMDGPU register-access macros. For compiler or tooling research, this file is a dense macro namespace and a good test case for preprocessing, symbol indexing, duplicate macro values, and large generated-header handling.

### Chunk 2: `chunk-8446d9ca8991-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 9.0 hardware. It defines `#define` constants mapping symbolic register names to MMIO/register offsets, plus paired `*_BASE_IDX` constants indicating the register address space/base index. The visible portion is entirely preprocessor data: no functions, types, includes, or executable logic.

Important visible register groups are organized by `addressBlock` comments:

- `gc_cppdec2` / base `0xc600`: CP scheduler doorbell controls, EDC counters, MQD base/control, RB status, UTCL1 status, soft reset, CPC graphics control.
- `gc_spipdec` / base `0xc700`: SPI arbitration, shader/debug/trap controls, compute queue reset, CU resource reserve registers, compute wavefront context save.
- `gc_cpphqddec` / base `0xc800`: HQD/HPD queue descriptor state including MQD addresses, queue active/VMID/priority/quantum, PQ/IB/EOP pointers, doorbell control, dequeue/offload/semaphore/message/atomic/context-save registers.
- `gc_didtdec`, `gc_gccacdec`: DIDT/CAC/EDC power, droop, threshold, status, and indirect index/data registers.
- `gc_tcpdec`: TCP watchpoint, GATCL1/UTCL1, DSM, and performance filter registers.
- `gc_gdspdec`: GDS VMID base/size tables for VMIDs 0-15, GWS/OA VMID registers, reset/resource controls, context-switch counters.
- `gc_rasdec`: RAS signature control/mask and per-block signature registers.
- `gc_gfxdec0` / base `0x28000`: graphics context registers for DB/CB/PA/SC/SPI/VGT/SX state, including depth/stencil/color targets, scissors/viewports, blend state, shader input controls, streamout, tessellation, rasterization, and render-target slots 0-7.
- `gc_gfxudec` / base `0x30000`: CP user/config registers for EOP/fence addresses, streamout and pipeline statistics counters, scratch registers, atomic preops, coherency, DMA, indirect buffer base/size, completion status, draw/dispatch/index indirect addresses, GDS backup, GRBM/VGT/WD/IA state.

The main symbols are `mm...` register offset macros and their `mm..._BASE_IDX` companions. Most earlier blocks use `BASE_IDX 0`; context/user graphics blocks use `BASE_IDX 1`, which is ABI-relevant because AMDGPU register access helpers commonly combine an offset with a base-index table. Several aliases intentionally share offsets, for example `mmCP_HQD_DMA_OFFLOAD` and `mmCP_HQD_OFFLOAD` at `0x125e`, `mmCP_HQD_HQ_SCHEDULER0` and `mmCP_HQD_HQ_STATUS0` at `0x1265`, `mmCP_PIPEID` and `mmCP_RINGID` at `0x00d9`, and `mmCP_ATOMIC_PREOP_*` with `mmCP_ME_ATOMIC_PREOP_*`.

Dependencies are implicit: this header is meant to be consumed by AMDGPU driver code and register-field headers, not compiled independently for behavior. Its values must match the hardware packet/register programming model for GC 9.0. Integration risk is high if edited manually: a wrong offset or base index can cause reads/writes to hit unrelated GPU registers, affecting command processor queues, memory coherency, rendering state, power/EDC controls, or RAS diagnostics.

Study notes: treat this as generated hardware ABI data. The visible chunk starts mid-definition and ends truncated, so header guards, provenance comments, include relationships, and the rest of `gc_gfxudec` are not visible here. When reading driver code, distinguish register offset aliases from duplicate mistakes, and always pair an `mm*` macro with the matching `*_BASE_IDX` where helper APIs require both.

### Chunk 3: `chunk-8446d9ca8991-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GFX Core 9.0. It contains only preprocessor constants: `mm*` symbols for memory-mapped register offsets plus matching `*_BASE_IDX` values, and `ix*` symbols for indexed register spaces. The visible file portion is data, not executable logic.

Important visible register groups include:

- Primitive/raster trap and thread-trace registers: `mmPA_SC_*TRAP_SCREEN_*`, `mmSQ_THREAD_TRACE_*`, `mmSQC_*`.
- GDS and SPI configuration: `mmGDS_*`, `mmSPI_CONFIG_CNTL*`.
- Performance counter data registers under `gc_perfddec`, with counters for CP, GRBM, WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA, TD, TCP, TCC/TCA, CB, DB, RLC, and RMI.
- Performance counter selector/control registers under `gc_perfsdec`, including `mm*_PERFCOUNTER*_SELECT`, `mmCP_PERFMON_CNTL`, `mmSQ_PERFCOUNTER_CTRL`, and RLC SPM ring/sample-delay controls.
- RLC control and firmware-facing registers under `gc_rlcpdec`, including safe mode, timers, GPM scratch/general registers, power-gating/load-balance controls, SRM controls, SMU command/argument registers, UTCL1 status/error registers, semaphores, and prewalker controls.
- Power/clock gating registers under `gc_pwrdec` and `gc_ea_pwrdec`, including many `mmCGTS_CU*_*_CTRL_REG` per-CU controls and `mmCGTT_*_CLK_CTRL` clocks.
- Virtualization/IOMMU-related registers under `gc_utcl2_vmsharedhvdec` and `gc_hypdec`, including per-VF framebuffer offsets, MARC base/reloc/length fields, ATS controls, CP/RLC microcode access aliases, GRBM hypervisor CAM access, and RLC GPU IOV scheduling/status registers.
- Indexed spaces: `gccacind` CAC weights/accumulators/overrides, `secacind`, `sqind` wave debug state, and `didtind` dynamic power/throttling control and stall/event counters.

Dependencies are implicit C preprocessor use by AMDGPU driver code. Consumers likely include register access macros that combine these offsets with ASIC register helpers and base-index metadata. This header does not include types, functions, includes, or validation; correctness depends on exact numeric alignment with hardware documentation/generated register databases.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code uses these constants to read/write GPU registers, program performance monitoring, load/control microcode paths, configure power management, and interact with virtualization/hypervisor-visible GPU state. The duplicated aliases, such as `mmCP_HYP_PFP_UCODE_ADDR` and `mmCP_PFP_UCODE_ADDR` sharing `0x5814`, are intentional hardware-name aliases visible in this chunk.

Risks and study notes:

- Register numbers are fragile. A one-value typo can silently target unrelated hardware state.
- `*_BASE_IDX` is consistently `1` in this chunk for `mm*` registers; indexed `ix*` registers do not show base-index companions.
- Some low/high counter ordering is not uniform by name order, for example SPI counters list `HI` before `LO`; consumers must use the named macros, not assume stride/order patterns blindly.
- Many register ranges are sparse, with deliberate gaps; code should not generate accesses by naive contiguous iteration unless backed by known hardware layout.
- The file is partial in this prompt: it begins mid-definition and ends with `#endif`, so include guards, license text, and earlier register blocks are not visible here.
