# Chunk Research: chunk_82c1d94f1b1b_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 29436-31960

## Scope

This chunk is part of a generated-style AMD GC 9.4.2 register mask header. It contains preprocessor constants only: register-name comments followed by `#define` pairs for bitfield `__SHIFT` offsets and `_MASK` values. There are no C functions, structs, typedefs, executable statements, or local control-flow constructs in this range.

The slice starts in the middle of `VM_L2_MM_GROUP_RT_CLASSES`, carrying only the final shift and all masks for group RT class bits, and ends on the `//GC_CAC_ACC_SPI1` register comment before that register's bitfield definitions appear in the next chunk.

## APIs and Definitions

The public surface is the macro API consumed by AMDGPU register programming code. Macros are named as:

- `<REGISTER>__<FIELD>__SHIFT` for the field's least-significant bit.
- `<REGISTER>__<FIELD>_MASK` for the field mask within a 32-bit register value.

Major definition groups in this chunk:

- VM L2 and ECC controls: `VM_L2_BANK_SELECT_RESERVED_CID`, `VM_L2_BANK_SELECT_RESERVED_CID2`, `VM_L2_CACHE_PARITY_CNTL`, `VM_L2_CGTT_CLK_CTRL`, `VM_L2_CGTT_BUSY_CTRL`, `VML2_MEM_ECC_*`, `VML2_WALKER_MEM_ECC_*`, `UTCL2_MEM_ECC_*`, `UTCL2_EDC_MODE`, and `UTCL2_EDC_CONFIG`.
- `gc_utcl2_vml2pldec`: `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG`, plus `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`.
- `gc_utcl2_vml2prdec`: `MC_VM_L2_PERFCOUNTER_LO` and `MC_VM_L2_PERFCOUNTER_HI`.
- `gc_utcl2_vml2vcdec`: `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`, `VM_CONTEXTS_DISABLE`, invalidate engine semaphore/request/ack registers for engines 0-17, invalidate address-range registers for engines 0-17, and VM context page-table base/start/end address registers for contexts 0-15.
- `gc_utcl2_vmsharedhvdec`: per-VF frame-buffer size/offset registers for VF0-VF15, four MARC base/reloc/length register sets, PCIe ATS enable controls for PF and VF0-VF15, active function ID, and XGMI GPU IOV enable bits.
- `gc_utcl2_vmsharedpfdec`: PF/shared aperture and memory mapping controls such as `MC_VM_FB_OFFSET`, system aperture default address, steering, virtual reset request, memory light-sleep timing, cacheable DRAM aperture, local HBM aperture/lock, `UTCL2_CGTT_CLK_CTRL`, XGMI LFB controls, and host mapping mode.
- `gc_utcl2_vmsharedvcdec`: FB/AGP/system aperture bounds and `MC_VM_MX_L1_TLB_CNTL`.
- `gccacind`: GC CAC control, override select/value, per-block CAC weight registers, and accumulator registers through `GC_CAC_ACC_SPI0`; the `GC_CAC_ACC_SPI1` header comment is present but its macros are outside this chunk.

## Control Flow

There is no runtime control flow. The only ordering is declaration order in the header:

1. Continuation of VM L2 masks from the previous chunk.
2. VM L2 reservation, parity, clock-gating, ECC, and EDC bitfields.
3. UTCL2 VM performance counter configuration and result bitfields.
4. VM context, invalidation, and page-table address families repeated by context or engine index.
5. Shared HV/PF/VC VM aperture and virtualization families.
6. Beginning of the GC CAC indirect block.

Any apparent flow, such as invalidate `SEM` -> `REQ` -> `ACK` or low/high address pairs, is hardware protocol implied by register naming, not code implemented in this header.

## State and Data Model

The macros describe 32-bit register layouts and bit ranges. Important state families visible here include:

- VM L2 reserved client state: two reserved CID registers encode read/write client IDs, enable state, and cache invalidation/private invalidation controls.
- Error injection and reporting state: VML2, VML2 walker, and UTCL2 ECC index/control/status registers share the same delay, injection, SEC/DED counter, write-counter, test FUE, UCE, and FED fields.
- VM context state: contexts 0-15 share identical `CNTL` fields for context enable, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute faults.
- Invalidation state: engines 0-17 expose semaphore bits, per-VMID invalidate request bits, flush type, L2/L1 invalidate selectors, protection-fault status clearing, logging, per-VMID acknowledgements, and logical page address range low/high fields.
- Address aperture state: page-table base/start/end registers split logical page numbers across LO32 and HI32 words; frame-buffer, AGP, system aperture, cacheable DRAM, local HBM, MARC, and XGMI/LFB fields define address windows and relocation ranges.
- Virtualization state: VF0-VF15 fields appear in per-VF FB size/offset, PCIe ATS control, XGMI GPU IOV enable, active function ID, and virtual reset request fields.
- GC CAC state: `GC_CAC_CNTL` controls force-disable, threshold, block ID, and signal ID; `GC_CAC_OVR_SEL`/`GC_CAC_OVR_VAL` expose full 32-bit override values; `GC_CAC_WEIGHT_*` registers pack one or two 16-bit signal weights; `GC_CAC_ACC_*` registers expose full 32-bit accumulator fields.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- It must be included together with the matching address-offset header, likely the companion `gc_9_4_2_offset.h`, because this file provides field masks/shifts but not register addresses.
- Callers are expected to combine these macros with AMDGPU register access helpers or generic bitfield utilities. This chunk itself defines no helper functions.
- Macro naming must remain synchronized with hardware register names and with any code that token-pastes register and field names.
- The chunk is internally repetitive by hardware instance index. Consumers may rely on the existence of contiguous suffix families such as `VM_CONTEXT0`-`VM_CONTEXT15`, `VM_INVALIDATE_ENG0`-`VM_INVALIDATE_ENG17`, `MC_VM_FB_SIZE_OFFSET_VF0`-`VF15`, and `VM_PCIE_ATS_CNTL_VF_0`-`VF_15`.

## Risks and Edge Cases

- Boundary risk: line 29436 begins inside `VM_L2_MM_GROUP_RT_CLASSES`; the earlier group shift definitions and register comment are in the previous chunk. A per-file report must merge this with chunk 0012 to avoid treating these masks as orphaned.
- Boundary risk: line 31960 contains only `//GC_CAC_ACC_SPI1`; the corresponding shift/mask macros start in chunk 0014. A merger should attach this comment to the following chunk's definitions.
- Generated-header fragility: changing names, numeric values, or suffix spelling can silently break register programming code at compile time or, worse, write wrong hardware bits if masks remain syntactically valid.
- Repetition risk: many families are copied across indices with identical layouts. Manual edits can introduce one-off inconsistencies across contexts, engines, VFs, or CAC blocks.
- Width/sign risk: constants use `L` suffixes and include high-bit masks such as `0x80000000L` and full masks such as `0xFFFFFFFFL`; users should treat register values as unsigned 32-bit quantities to avoid signed-long surprises on platforms where `long` width/sign affects expressions.
- Protocol risk: invalidate request, acknowledgement, and range registers are just bit definitions. Correct sequencing, polling, and synchronization must be implemented by users elsewhere.
- Hardware-configuration risk: fields that enable ATS, XGMI GPU IOV, VM contexts, PF/VF resets, ECC injection, cache invalidation, and CAC overrides can affect memory translation, virtualization isolation, diagnostics, and power/performance behavior if used with incorrect values.

## Unresolved Cross-Chunk References

- Previous chunk 0012 contains the start of `VM_L2_MM_GROUP_RT_CLASSES`, including its comment and most/all `__SHIFT` definitions before the final group-31 shift line captured here.
- Next chunk 0014 contains the bitfield definitions for `GC_CAC_ACC_SPI1` and likely the remainder of the `gccacind` accumulator family.
- Register addresses, enum meanings for fields such as performance selectors, flush type, steering mode, memory type, and hardware sequencing semantics are not defined in this mask header slice and must be resolved from companion offset headers, AMDGPU users, or hardware documentation.
