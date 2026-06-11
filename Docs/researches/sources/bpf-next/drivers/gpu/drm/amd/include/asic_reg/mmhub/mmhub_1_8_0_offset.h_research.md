# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h/chunk-2f5e26c06bbb-00001-of-00002_research.md` |
| 2 | 262144-353613 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h/chunk-2f5e26c06bbb-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2f5e26c06bbb-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for MMHUB 1.8.0. It defines preprocessor constants mapping hardware register symbolic names to numeric offsets, plus matching `*_BASE_IDX` constants, all currently `0`. The file is guarded by `_mmhub_1_8_0_OFFSET_HEADER` and contains no functions, structs, includes, or executable logic.

Important symbols are grouped by visible `addressBlock` comments. The chunk covers DAGB decoder blocks `aid_mmhub_dagb_dagbdec0` through `dagbdec4`, MMEA blocks `aid_mmhub_ea_mmeadec0` through `mmeadec4`, and the start of `aid_mmhub_pctldec0`. DAGB register families include read/write client selectors (`regDAGB*_RDCLI*`, `regDAGB*_WRCLI*`), control registers, GMI controls, clock controls, VC controls, credit controls, pending-status registers, FIFO/error status, and performance counters. MMEA register families include DRAM/GMI/IO client-to-group maps, group-to-VC maps, lazy/CAM/page burst controls, priority and urgency controls, SDP arbitration/credit/reserve controls, perf counters, ECC/error status, DSM controls, and clock/EDC/misc controls. PCTL begins with deep-sleep, power-gating, and slice configuration registers before the chunk cuts off at `regPCTL0_SLICE`.

Dependencies are purely preprocessor-level: downstream C code can include this header to reference stable register names instead of numeric literals. The paired `*_BASE_IDX` values are likely consumed with register access macros that combine an offset with a hardware base index, but the actual access API is not visible in this chunk.

Its integration role is hardware ABI support for AMD DRM MMHUB programming. These constants are part of the contract between driver code and ASIC register layout; correctness matters for initialization, power management, error handling, performance counters, and memory-hub arbitration paths.

Risks are mostly data integrity risks. A wrong hex offset or mismatched symbol name would silently direct MMIO reads/writes to the wrong register. The repeated block patterns reduce conceptual complexity but make copy/paste or generator defects hard to spot manually. There are intentional-looking address gaps, such as between some GMI and IO MMEA ranges, so missing numeric continuity alone should not be treated as an error without the full hardware spec. This is also only chunk 1 of 2, so the PCTL block and closing guard are incomplete here.

Study notes: read this as a register map, not as logic. Track blocks by prefix: `DAGB*` for per-slice read/write hub datapath controls, `MMEA*` for memory/IO arbitration and error/perf controls, and `PCTL0` for power/deep-sleep control. When researching uses, search for concrete symbols like `regMMEA0_ERR_STATUS`, `regDAGB0_FATAL_ERROR_STATUS0`, or `regPCTL0_MMHUB_DEEPSLEEP_OVERRIDE` rather than the file name alone.

### Chunk 2: `chunk-2f5e26c06bbb-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`

This chunk is a generated-style AMDGPU MMHUB 1.8.0 register offset header. It defines symbolic MMIO register offsets and matching `_BASE_IDX` constants for MMHUB address blocks, mainly VM/TLB/cache/performance-counter control surfaces. All visible `_BASE_IDX` values are `0`.

Important register groups visible here include:

- `PCTL0_*`: slice and UTCL2 misc/deep-sleep/busy configuration near the start of the chunk.
- `MC_VM_MX_L1_*`: L1 TLB status and L1 performance counter configuration/result registers.
- `ATC_L2_*`: ATC L2 control, cache data, status, clock-gating, memory power, DSM index/control, and performance counter registers.
- `VM_L2_*` / `VML2_*` / `UTCL2_*`: VM L2 control/status, dummy/protection fault reporting, identity aperture configuration, ECC/EDC controls, clock-gating, and cache parity registers.
- `VM_CONTEXT[0-15]_*`: per-VM-context control plus page table base/start/end address low/high register pairs.
- `VM_INVALIDATE_ENG[0-17]_*`: invalidate semaphore, request, acknowledgement, and address-range low/high registers for 18 invalidate engines.
- `MC_VM_*`: framebuffer, AGP, system aperture, MMIO, DRAM/cacheable range, HBM/local memory, XGMI, host mapping, and shared virtualization registers.
- `*_VF[0-15]`: virtualization/SR-IOV-oriented framebuffer size/offset and PCIe ATS control registers.
- `MM_CANE_*`: CANE clock/error status registers, including correctable and uncorrectable error status low/high pairs.

Dependencies are purely preprocessor-level: consumers include this header to use named register constants instead of raw offsets. The header itself has no functions, types, includes, or runtime logic in this chunk. It relies on surrounding include guards, visible only at the closing `#endif`; the opening guard is outside the provided chunk.

Integration role: these constants are ABI/hardware-interface relevant. AMDGPU MMHUB code can pass these offsets to register read/write helpers, table initializers, debug paths, VM setup, TLB invalidation, ECC handling, performance counter configuration, and virtualization setup. The symbolic naming preserves register intent while keeping driver code tied to ASIC-specific offset maps.

Risks and maintenance notes:

- This is offset data, so a single wrong value can cause reads/writes to hit the wrong hardware register.
- Many register families are regular sequences, but not all ranges are contiguous; code must not assume arithmetic layout unless validated against this header.
- Low/high address pairs are common and must be programmed consistently.
- Invalidate engines span `0-17`, while VM contexts and VF controls span `0-15`; mixing those bounds would be an easy off-by-range bug.
- The chunk starts mid-file with a truncated-looking first symbol (`4_CFG_DAGB_BUSY`), so analysis of the complete preceding macro name and guard context is unavailable from this prompt.
