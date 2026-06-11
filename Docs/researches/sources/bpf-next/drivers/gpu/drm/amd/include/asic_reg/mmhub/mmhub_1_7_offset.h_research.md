# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h/chunk-2bdb9390f720-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h/chunk-2bdb9390f720-00002-of-00003_research.md` |
| 3 | 524288-543650 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h/chunk-2bdb9390f720-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2bdb9390f720-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`

Partial view of an AMDGPU MMHUB 1.7 register-offset header. The visible code is preprocessor-only: copyright/license text, include guard `_mmhub_1_7_OFFSET_HEADER`, and many `#define` constants mapping hardware register names to numeric offsets, each paired with a `*_BASE_IDX` macro currently set to `0`.

Important visible register groups:

- `mmhub_dagb_dagbdec0` through `mmhub_dagb_dagbdec5`, with commented base addresses `0x68000`, `0x68200`, `0x68400`, `0x68600`, `0x68800`, and `0x68a00`.
- Each `DAGB` block is highly regular, covering read clients `RDCLI0..15`, write clients `WRCLI0..15`, read/write control, GMI control, DAGB address/data path controls, virtual-channel controls, credit controls, pending-status registers, fatal-error registers, FIFO status, perf counters, and reserved slots.
- Offsets advance in aligned block ranges: `DAGB0` starts at `0x0000`, `DAGB1` at `0x0080`, through `DAGB5` at `0x0280`.
- `mmhub_ea_mmeadec0` starts at commented base `0x68c00`, with offsets visible from `0x0300` to `0x0415`.
- `mmhub_ea_mmeadec1` starts at commented base `0x69100`, with offsets visible from `0x0440`; the chunk ends mid-definition at `regMMEA1_EDC_CNT3`, so this source view is not syntactically complete.

The `MMEA` blocks define DRAM, GMI, and IO arbitration/addressing controls: client-to-group maps, group-to-VC maps, lazy timers, CAM controls, page/group burst controls, priority aging/queue/fixed/urgency/quantum controls, address normalization base/limit/offset registers, address decoder chip-select registers, masking, SDP arbitration/priority/credit registers, latency/perf counters, EDC, DSM, clock control, error status, and misc controls.

Dependencies are minimal in the visible chunk: there are no includes, functions, structs, or executable logic. Integration is through macro expansion by AMDGPU driver code or generated register-access helpers that need stable symbolic names for MMHUB 1.7 MMIO/register offsets.

Main risks are ABI/hardware-map correctness risks. Any wrong numeric value can redirect reads or writes to the wrong hardware register. The repeated generated pattern makes manual edits error-prone, and gaps in the offset sequence appear meaningful rather than accidental. The chunk is partial, so do not validate include-guard closure, full register coverage, or compile correctness from this view alone.

### Chunk 2: `chunk-2bdb9390f720-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`

Partial AMDGPU MMHUB 1.7 register-offset header. This chunk is a generated-style C preprocessor map from symbolic register names to MMIO register offsets, plus paired `*_BASE_IDX` macros, all visible base indices set to `0`.

Purpose: provide compile-time register identifiers for AMD MMHUB blocks used by driver code that reads/writes ASIC registers through AMDGPU register-access helpers.

Important symbols/configuration:
- `regMMEA2_*` through `regMMEA5_*`: repeated MMEA address-decode blocks for `mmhub_ea_mmeadec2` to `mmhub_ea_mmeadec5`, with base-address comments `0x69600`, `0x69b00`, `0x6a000`, `0x6a500`.
- Each MMEA block defines DRAM/GMI/IO arbitration and priority registers, address normalization registers, address decoder chip-select registers, SDP arbitration/credits/reserve registers, performance counters, EDC/error/status, DSM, clock gating, and miscellaneous control registers.
- L1/L2 MMU/TLB blocks include:
  - `regMC_VM_MX_L1_TLB*_STATUS`
  - `regMC_VM_MX_L1_PERFCOUNTER*_CFG`, `*_LO`, `*_HI`
  - `regATC_L2_*`
  - `regL2TLB_*`
  - `regVM_L2_*`
  - `regVM_CONTEXT*_*`
- VM context programming symbols visible include context control, invalidate engine semaphore/request/ack registers, invalidate address ranges, and per-context page-table base/start/end low/high 32-bit register pairs.
- The chunk ends mid-definition at `regVM_CONTEXT13_PAGE_TABLE_END_ADDR_HI32_BASE_IDX`, so the source file continues beyond this excerpt.

Dependencies/integration:
- No functions, structs, includes, or runtime logic are visible in this chunk.
- These macros are intended to be consumed by AMDGPU/MMHUB implementation code and possibly paired with separate mask/shift headers for bitfield definitions.
- The register names encode hardware block topology and are ABI/binary-tooling relevant because changing numeric offsets would alter hardware programming behavior.

Risks:
- Manual edits are high risk: offsets are dense, repeated, and patterned; a single wrong hex value can target the wrong hardware register.
- The repeated MMEA2-5 layout has gaps and non-contiguous jumps, so consumers should not assume every logical register is sequential.
- The chunk is partial at both boundaries; do not infer the complete header guard, earlier blocks, later VM context definitions, or include relationships from this excerpt alone.
- Since all visible `*_BASE_IDX` values are `0`, any code relying on alternate base indices is not represented here.

Study notes:
- Treat this as generated hardware metadata, not hand-authored logic.
- Useful pattern: MMEA block offsets advance by `0x140` between instances here: MMEA2 starts at `0x0580`, MMEA3 at `0x06c0`, MMEA4 at `0x0800`, MMEA5 at `0x0940`.
- VM invalidate engines are enumerated visibly from `0` through `17`, with separate `SEM`, `REQ`, `ACK`, and address-range low/high registers.
- Page-table base/start/end registers are split into `LO32`/`HI32` pairs per VM context.

### Chunk 3: `chunk-2bdb9390f720-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`

This chunk is the tail of an AMDGPU MMHUB 1.7 register-offset header. It defines C preprocessor constants mapping MMHUB memory-management register names to numeric register offsets, plus matching `_BASE_IDX` constants. The visible content is entirely declarative: no functions, structs, control flow, or runtime logic.

Important symbols include the final VM context page-table end address registers for contexts 14 and 15, then several MMHUB shared virtualization and aperture register blocks:

- `regVM_CONTEXT14_PAGE_TABLE_END_ADDR_LO32/HI32` and `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_LO32/HI32`: low/high 32-bit page-table end address registers for VM contexts 14 and 15.
- `regMC_VM_FB_SIZE_OFFSET_VF0` through `regMC_VM_FB_SIZE_OFFSET_VF15`: per-virtual-function framebuffer size/offset registers.
- `regMC_VM_MARC_BASE_*`, `regMC_VM_MARC_RELOC_*`, `regMC_VM_MARC_LEN_*`: four indexed MARC base, relocation, and length register pairs split into low/high halves.
- `regVM_PCIE_ATS_CNTL` and `regVM_PCIE_ATS_CNTL_VF_0` through `_VF_15`: PCIe ATS control registers for PF/global and per-VF use.
- `regMC_SHARED_ACTIVE_FCN_ID`, `regMC_VM_XGMI_GPUIOV_ENABLE`: shared virtualization / GPU IOV related controls.
- `regMC_VM_FB_OFFSET`, aperture defaults, steering, virtual reset, power, cacheable DRAM, local HBM, XGMI LFB, and host mapping controls in `mmhub_utcl2_vmsharedpfdec`.
- `regMC_VM_FB_LOCATION_BASE/TOP`, AGP aperture, system aperture low/high, and `regMC_VM_MX_L1_TLB_CNTL` in `mmhub_utcl2_vmsharedvcdec`.

Dependencies are implicit: this header is meant to be included by AMDGPU driver code or generated register-access helpers that use `reg*` constants with MMIO read/write macros. The `_BASE_IDX` values are all `0` in this visible chunk, so consumers likely combine these constants with a register base table or ASIC-specific accessor convention elsewhere.

Integration role: this file provides ABI/binary-tooling-relevant hardware register addresses for MMHUB 1.7. Correct numeric values are critical because driver code will program GPU memory-management, virtualization, aperture, ATS, XGMI, and framebuffer mapping behavior through these offsets.

Risks and study notes:

- This appears generated or vendor-derived; manual edits are high risk because a one-value drift can target the wrong hardware register.
- Many registers are indexed sequences. The visible offsets are mostly contiguous, so gaps such as missing `0x0cf0`, `0x0d09`, and `0x0d0a` may be intentional reserved holes.
- Low/high address pairs must be programmed consistently by consumers; this header only names offsets and does not encode ordering or atomicity requirements.
- Per-VF registers span VF0-VF15, indicating SR-IOV/GPU virtualization relevance. Consumers should avoid assuming a smaller VF count unless guarded elsewhere.
- The chunk ends with `#endif`, so this is the closing portion of the header; include guards and earlier register blocks are not visible here.
