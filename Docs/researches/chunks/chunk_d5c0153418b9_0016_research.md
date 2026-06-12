# Chunk Research: chunk_d5c0153418b9_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 37461-39894

## Scope

This chunk is a middle slice of the generated GC 10.3.0 ASIC register shift/mask header. It contains 2,166 preprocessor definitions for register fields, all following the generated `#define <REGISTER>__<FIELD>__SHIFT <bit>` and `#define <REGISTER>__<FIELD>_MASK <bitmask>` pattern. There are no functions, structs, enums, includes, executable statements, or runtime branches in this range.

The chunk begins in the final mask definitions for `SDMA1_PUB_REG_TYPE1`, then covers `SDMA1_PUB_REG_TYPE2`, `SDMA1_PUB_REG_TYPE3`, and `SDMA1_VM_CNTL`. It then defines SDMA2 and SDMA3 hypervisor decode type masks, GCVM shared virtualization/IOMMU fields, PSP-visible firewall violation fields, GCVM L2/translation-assist fields, and a large part of the normal SDMA2 decode block. It ends at `SDMA2_PAGE_IB_CNTL`, before the following page IB pointer/base/status registers.

## API Surface

The exposed API is macro-only bitfield metadata for GC 10.3.0 MMIO registers. Consumers pair these macros with matching register address definitions and AMDGPU register helper macros to encode or decode 32-bit hardware register fields.

Major macro groups visible in this chunk:

- `SDMA1_*` tail public register type maps: `SDMA1_PUB_REG_TYPE2`, `SDMA1_PUB_REG_TYPE3`, and `SDMA1_VM_CNTL` define bit positions identifying which public SDMA1 registers are included in grouped save/restore or access maps.
- `SDMA2_*` hypervisor decode groups under `gc_sdma2_sdma2hypdec`: ucode address/data, VM context base/control, active VF/PF function identity, virtual reset, VF enable, context register type maps, public register type maps, and VM control.
- `SDMA3_*` hypervisor decode groups under `gc_sdma3_sdma3hypdec`: the same generated layout as SDMA2 for the third SDMA instance's hypervisor-visible ucode, VM, VF, context, and public register type masks.
- `GCMC_VM_*`, `GCVM_*`, `GCUTCL2_*`, and `GCUTC_*` under GCVM shared blocks: per-VF frame-buffer size/offset fields, MARC base/relocation/length fields, IOMMU control and optimization fields, XGMI GPU IOV enable bits, L2 client ID controls/status, VMID translation bypass, GPU host translation enable, and GPUVA/VMID translation assist request/response fields.
- `CPC_PSP_DEBUG`, `CPG_PSP_DEBUG`, `RLC_FWL_FIRST_VIOL_ADDR`, and `RLC_SRM_FWL_FIRST_VIOL_ADDR`: PSP/debug and firewall violation address/status fields.
- Normal SDMA2 decode block under `gc_sdma2_sdma2dec`: power/clock/control/chicken bits, global timestamp, paging context, address configuration, status registers, EDC, UTCL1 translation/cache/XNACK/status controls, ordering LUTs, physical address/error logging, scratch/timestamp/status/queue reset, GFX ring/IB/context/doorbell/AQL/mid-command fields, and the beginning of PAGE ring/IB controls.

## Control Flow

There is no software control flow in this header chunk. The visible field names imply hardware programming sequences used by consumers elsewhere:

1. Register helpers select a register offset from the matching GC 10.3.0 address header.
2. Callers use the `*_MASK` and `*__SHIFT` constants to pack a field value into a read/modify/write MMIO operation, or to unpack fields from a register read.
3. SDMA setup code programs ring bases, read/write pointers, polling addresses, IB base/size fields, doorbells, VMID/privilege fields, AQL mode, and context state.
4. Runtime code polls status fields such as `IDLE`, `HALT`, `BUSY`, `CTXSW_READY`, `WPTR_UPDATE_PENDING`, `RB_CMD_IDLE`, UTCL1 read/write status, and queue reset status.
5. Error handling or virtualization code observes/clears EDC counters, UTCL1 fault/XNACK fields, firewall violation addresses, translation assist responses, queue reset requests, and virtual reset request masks.

The `*_REG_TYPE*` groups are not direct control paths themselves; they are bitmaps of register membership for context/public register categories. Their correctness matters to any code that saves, restores, filters, or virtualizes SDMA register access.

## State Model

The macros describe hardware state encoded in 32-bit MMIO registers. Important state categories visible in this chunk include:

- SDMA virtualization state: active VF ID, VF/PF reset request masks, VF enable, hypervisor VM context addresses, VMID/privilege controls, and per-instance context/public register type masks for SDMA2 and SDMA3.
- SDMA ring and IB state: GFX and PAGE ring enable/size/base/read/write pointer fields, read-pointer writeback configuration, write-pointer polling controls, IB enable/base/offset/size fields, skip counts, and sub-IB remaining size.
- SDMA context and preemption state: selected/idle/expired/exception/ctxsw/preempt status, context resume/session selection, CSA addresses, GFX preempt control, mid-command data registers, and mid-command control flags.
- Doorbell and pointer update state: doorbell enable/captured flags, doorbell log BE/data fields, doorbell offsets, write-pointer update failure/pending flags, and minor pointer update enable.
- Power, clock, and engine state: SDMA power control, clock gating/soft override/auto gating fields, freeze control, phase quantum settings, F32 controls/counter, and clock-gating register fields.
- Memory translation and fault state: GCVM L2 ID controls/status, host translation enable, translation bypass by VMID, GPUVA/VMID translation assist request/response fields, UTCL1 control/watermark/read-write status, invalidation, XNACK, timeout, and page-fault fields.
- Error and diagnostic state: EDC configuration/counters, SDMA status registers, error log, physical address capture, firewall first-violation addresses, PSP debug fields, scratch RAM address/data, timestamps, and reserved/dummy registers.
- GPU virtualization aperture state: per-VF `GCMC_VM_FB_SIZE_OFFSET_VF0` through `VF31`, MARC base/relocation/length registers, and XGMI GPU IOV enable bitmaps.

## Dependencies

This header is the shift/mask half of a generated register contract. It depends on the matching GC 10.3.0 register offset/header definitions for actual MMIO addresses and on AMDGPU register helper infrastructure that combines offset, mask, and shift macros.

Likely consumers are AMDGPU SDMA, virtualization/SR-IOV, PSP/RLC diagnostics, GCVM/IOMMU, and queue management code. The chunk by itself does not define access permissions, reset values, register addresses, value enumerations, or sequencing rules; those must come from neighboring generated headers, AMDGPU driver users, or hardware documentation.

The repeated SDMA2/SDMA3 hypervisor decode layouts depend on instance-specific address blocks remaining aligned. The normal SDMA2 decode fields must be paired with SDMA2 offsets, not the SDMA0/1/3 equivalents that may have similar field names elsewhere in the file.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any edited `__SHIFT` or `_MASK` value can silently corrupt MMIO programming while still compiling.
- Names are part of the API. AMD register access macros often use token pasting, so prefix, instance number, field spelling, and suffix conventions must remain exact.
- Several values use high-bit or full-width masks such as `0x80000000L`, `0xFFFFFFFFL`, `0xFFFF0000L`, and reserved high-bit ranges. Consumers must avoid sign-sensitive assumptions when manipulating these constants.
- The SDMA2 and SDMA3 hypervisor blocks are highly repetitive. Generator or hand-edit mistakes that mix instance prefixes would compile but target the wrong hardware instance.
- Reserved, dummy, and PSP/SMU-only fields are present. Treating these as ordinary programmable fields may violate hardware access rules or clobber reserved state.
- Command/status handshakes are visible in queue reset, context status, doorbell capture/logging, EDC clear, UTCL1 invalidation/XNACK/page status, and translation assist fields. Using status or clear fields as persistent configuration can lose events or leave hardware in an unexpected state.
- This range starts and ends mid-logical file section. Chunk-local completeness checks will see partial registers at both boundaries, which is expected for this oversized generated header.

## Unresolved Cross-Chunk References

- Lines before 37461 contain the start of `SDMA1_PUB_REG_TYPE1`; this chunk only includes its final five mask definitions.
- Earlier chunks likely contain SDMA0/SDMA1 normal and hypervisor decode blocks needed to compare instance layouts and verify that SDMA2/SDMA3 repetition is intentional.
- Lines after 39894 contain the rest of the SDMA2 PAGE IB/register context block, including the pointer, base, size, skip, context status, doorbell, watermark, AQL, and mid-command fields that mirror the GFX block visible here.
- The matching GC 10.3.0 offset/base-index headers are outside this chunk, so absolute MMIO addresses and register address-block base mappings cannot be resolved here.
- Runtime semantics for read-only status, write-one-to-clear fields, virtualization traps, PSP/SMU-only access, queue reset sequencing, UTCL1 invalidation/XNACK handling, and GPUVA translation assist policy are not encoded by these macros and require driver-user or hardware-documentation research.
