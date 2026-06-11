## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`

This chunk is a generated-style AMD GPU register offset header for the `gc_11_0_3` graphics IP block. It defines C preprocessor macros mapping symbolic register names to numeric MMIO/register offsets, plus matching `_BASE_IDX` macros, almost all set to `1`.

Purpose: provide compile-time constants used by AMD DRM driver code to read, write, program, or decode GPU hardware registers without hard-coding raw offsets.

Important visible symbol groups:

- Geometry / graphics frontend registers: `regVGT_*`, `regGE_*`, `regPA_SC_*`, `regPA_SU_*`, `regSPI_*`.
- Shader/thread tracing: `regSQ_THREAD_TRACE_USERDATA_*`, `regSQ_THREAD_TRACE_*`, `regSQ_PERFCOUNTER_*`, `regSQG_PERFCOUNTER_*`.
- GDS/global data share registers: `regGDS_*`, including atomics, streamout counters, and perf counters.
- Command processor RS64/MES/MEC/GFX registers under `gc_cprs64dec`, including `regCP_MES_*`, `regCP_MEC_*`, and `regCP_GFX_RS64_*`.
- Cache/interconnect blocks: `regGL1*`, `regGL2*`, `regCH*`.
- Performance monitor data and select blocks: `gc_perfddec` and `gc_perfsdec`, with many `*_PERFCOUNTER*_LO/HI`, `*_SELECT`, `*_SELECT1`, control, filter, and sample registers.
- RLC streaming performance monitor: `regRLC_SPM_*`.
- GDFLL/AVFS-related registers: `regGDFLL_*`, `regGRTAVFS_*` at the visible end.

Dependencies are purely preprocessor-level. This chunk contains no functions, structs, includes, conditional compilation, or type definitions. Its consumers must know how these offsets combine with the AMDGPU register access helpers and address block base/indexing conventions elsewhere.

Integration role: this file is ABI/binary-tooling relevant because incorrect offsets can cause the driver or diagnostic tooling to touch the wrong hardware register. The comments divide offsets by hardware `addressBlock` and show base addresses such as `0x32000`, `0x33400`, `0x34000`, and `0x36000`, while the defined register values are smaller encoded offsets such as `0x2800`, `0x2d00`, `0x3000`, and `0x3800`.

Risks:

- The chunk begins and ends mid-file, so include guards, generator metadata, and trailing definitions are unavailable here.
- Many register families are dense and repetitive; copy/generation errors would be hard to spot manually.
- Some symbolic aliases share the same offset, for example `regCP_MES_INTR_ROUTINE_START` and `regCP_MES_MTVEC_LO` both use `0x2801`, and their `_HI` variants both use `0x2802`. This may be intentional aliasing, but consumers must treat names as hardware-specific aliases, not unique addresses.
- Low/high counter ordering is not uniform across all groups: some define `_LO` then `_HI`, while visible `SPI` and `PC` perf counters define `_HI` before `_LO`. Code should use names, not assume adjacent ordering semantics.

Study notes: read this as a hardware register map, not executable logic. The key task is understanding which block owns a symbol, whether a pair is low/high, whether a register is data versus selector/control, and whether aliases point to the same offset. For compiler or binary-tooling work, these macros are useful as stable symbolic labels for decoding register accesses or command streams targeting AMD `gc_11_0_3`.
