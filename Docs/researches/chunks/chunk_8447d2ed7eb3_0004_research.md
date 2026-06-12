# Chunk Research: chunk_8447d2ed7eb3_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`
Line range: 7159-9630

## Scope

This chunk is a generated-style slice of the AMD MMHUB 9.1 register shift/mask header. It is preprocessor data only: no C functions, structs, enums, storage definitions, conditionals, or executable statements appear in the requested range.

The range contains 2,129 `#define` lines: 1,064 `__SHIFT` macros and 1,065 `_MASK` macros. The one-extra mask count is due to the range boundaries: line 7159 begins inside `VM_L2_SAW_CNTL3` after several shift definitions, and line 9630 ends inside `UTCL2_CGTT_CLK_CTRL` before the final masks for that register.

Visible address blocks and boundaries:

- Tail of `mmhub_l1tlb_vmtlspfdec`: remaining `VM_L2_SAW_*` fields, including system/SAW L2 cache control, context0 control, page-table bounds, context-disable bits, and pipe busy status.
- Complete `mmhub_utcl2_atcl2dec`: ATC L2 control, cache data, status/parity, memory low-power, and clock-gating fields.
- Complete `mmhub_utcl2_vml2pfdec`: VM L2 control/status/protection-fault controls, request-fault client grouping, reserved client-ID bank selection, cache parity controls, and clock-gating fields.
- Large `mmhub_utcl2_vml2vcdec` section: VM contexts 0-15, context-disable bits, invalidate-engine semaphores/requests/acks, and per-context page-table base/start/end address fields.
- Complete `mmhub_utcl2_vml2pldec` and `mmhub_utcl2_vml2prdec`: L2 performance counter configuration and result counter fields.
- Start of `mmhub_utcl2_vmsharedhvdec`: VF framebuffer size/offset, IOMMU, MARC, PCIe ATS, and partial UTCL2 clock-gating controls.

## APIs And Data Defined

The public API surface is a macro namespace used by AMD GPU register helper code:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field inside a MMIO register.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.
- The matching register offsets are not in this file; they come from `mmhub_9_1_offset.h`.

Major macro families in this chunk:

- `VM_L2_SAW_*`: SAW/system-address-window L2 cache controls, context0 protection-fault configuration, context0 page-table base/start/end bounds, per-context disable bits for contexts 0-15, and pipe busy readback.
- `ATC_L2_*`: address translation cache L2 request sizing, cache invalidation mode, cache-data readback fields, ATS request credit/invalidation delay, busy/parity status, memory light-sleep timing, and clock-gating override fields.
- `VM_L2_*`: main VM L2 cache controls, invalidation controls, L2 status/parity status, dummy page fault address/control, protection fault defaults and interrupt/crash behavior, request-fault client-ID grouping, reserved bank-select client IDs, cache parity injection/checking fields, and clock-gating fields.
- `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`: repeated per-VMID context enable, page-table depth/block size, retry behavior, and default/interrupt enables for range, dummy-page, PDE0, valid, read, write, and execute protection faults.
- `VM_CONTEXTS_DISABLE`: bit-per-context disable controls for VM contexts 0-15.
- `VM_INVALIDATE_ENG0_SEM` through `VM_INVALIDATE_ENG17_SEM`: one-bit invalidate-engine semaphore fields.
- `VM_INVALIDATE_ENG0_REQ` through `VM_INVALIDATE_ENG17_REQ`: per-engine invalidate request fields, including per-VMID invalidate mask, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, and clear-protection-fault-status-address request.
- `VM_INVALIDATE_ENG0_ACK` through `VM_INVALIDATE_ENG17_ACK`: invalidate-engine ACK fields for completion polling.
- `VM_CONTEXT0_PAGE_TABLE_BASE_ADDR_*` through `VM_CONTEXT15_PAGE_TABLE_BASE_ADDR_*`: split low/high page directory entry base fields.
- `VM_CONTEXT0_PAGE_TABLE_START_ADDR_*` and `VM_CONTEXT0_PAGE_TABLE_END_ADDR_*` through context 15: split logical page-number bounds for each context.
- `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG`, plus `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`, `MC_VM_L2_PERFCOUNTER_LO`, and `MC_VM_L2_PERFCOUNTER_HI`: MMHUB L2 performance counter selection, mode, enable, clear, trigger, saturation behavior, and 48-bit-ish result/compare fields.
- `MC_VM_FB_SIZE_OFFSET_VF0` through `MC_VM_FB_SIZE_OFFSET_VF15`: per-virtual-function framebuffer size and offset fields.
- `VM_IOMMU_*`, `MC_VM_MARC_*`, and `VM_PCIE_ATS_CNTL*`: IOMMU enable/performance optimization, four MARC base/reloc/length windows with enable/read-only controls, and PCIe ATS/STU enable fields for PF and VFs 0-15.
- Partial `UTCL2_CGTT_CLK_CTRL`: only `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_OVERRIDE_EXTRA`, and `MGLS_OVERRIDE` fields are fully or partly visible; later masks for soft-stall and soft override are outside the requested line range.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is register-map order from generated ASIC metadata:

1. Finish a partially visible `VM_L2_SAW_CNTL3` register, then define SAW L2 context and status registers.
2. Define ATC L2 controls and status.
3. Define VM L2 controls, fault behavior, request-fault grouping, cache parity, and clock gating.
4. Define 16 VM context control registers, context-disable bits, 18 invalidate-engine semaphore/request/ack groups, and context page-table base/start/end registers.
5. Define L2 performance counter configuration/result registers.
6. Begin shared hypervisor/IOMMU/VF/MARC/ATS/UTCL2 control definitions.

Runtime behavior is entirely in consumers that include this header, combine these masks with offsets from `mmhub_9_1_offset.h`, and issue register reads/writes through AMDGPU/DC register helper macros.

## State And Data Effects

This header slice has no direct state effects. It does not touch hardware, allocate memory, mutate driver objects, or perform synchronization.

The constants indirectly define how consuming code mutates MMHUB hardware state. Fields in this chunk can affect:

- VM context enablement, page-table depth/block size, and logical aperture bounds.
- VM fault policy, including interrupt/default behavior, retry/no-retry handling, crash-on-fault bits, and saved fault address clearing.
- L1/L2 TLB and cache invalidation for selected VMIDs and invalidate engines.
- L2/ATC cache update behavior, force-miss/parity injection, busy/parity status interpretation, and power/clock gating.
- Per-VF framebuffer aperture sizing and offsetting for SR-IOV-style virtualization.
- IOMMU, ATS, and MARC address translation/relocation controls.
- Performance counter event selection, triggering, clearing, and result reads.

Because these are bit contracts, a wrong mask or shift can compile cleanly while causing silent writes to adjacent hardware fields.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v1_0.c` includes `mmhub/mmhub_9_1_offset.h` and this `mmhub/mmhub_9_1_sh_mask.h`. In that consumer, the header participates in SOC15 register naming and address/mask availability for the VCN 1.0 stack.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c` includes the same offset and shift/mask headers while building DCN 1.0 resource/register tables.
- The matching offset contract is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_offset.h`; this chunk does not provide register addresses or base-index values.
- AMDGPU/DC register helper macros such as SOC15 register accessors and DC `SR`/`SRI`-style table constructors depend on exact macro spelling. Token-pasting consumers generally fail at compile time on missing names but cannot detect numerically wrong masks.
- The authoritative source for numeric shifts and masks is external generated ASIC register metadata. This file is a generated output artifact, not a place where higher-level sequencing rules are encoded.

## Risks And Invariants

- Boundary risk at the start: lines 7156-7158 define the first three `VM_L2_SAW_CNTL3` shifts (`BANK_SELECT`, `L2_CACHE_UPDATE_MODE`, and `L2_CACHE_UPDATE_WILDCARD_REFERENCE_VALUE`) outside this chunk, while their masks are inside this chunk. A merged report must combine both sides to fully describe `VM_L2_SAW_CNTL3`.
- Boundary risk at the end: `UTCL2_CGTT_CLK_CTRL__SOFT_STALL_OVERRIDE_MASK` and `UTCL2_CGTT_CLK_CTRL__SOFT_OVERRIDE_MASK` are on lines 9631-9632 outside this chunk, while their shift macros are inside. The next address block starts at line 9635.
- Repetition is a core invariant. `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`, page-table base/start/end registers, invalidate engines 0-17, VF size/offset registers 0-15, and MARC windows 0-3 are generated repeated layouts. Instance-number drift can compile but program the wrong VM context, engine, VF, or MARC window.
- `__SHIFT` and `_MASK` names must remain paired. A correct field name with a stale numeric value is more dangerous than a missing macro because it can silently modify or read the wrong bit range.
- Invalidation fields require hardware sequencing outside this header: semaphore acquisition, request issue, ACK polling, cache/TLB selection, and clearing fault status must be ordered by consumer code.
- Fault-control fields mix interrupt enables, default behavior, retry behavior, saved-address clearing, and crash policy. A consumer-side misunderstanding can change recoverable VM faults into hangs, lost diagnostics, or GPU resets.
- Address fields are split into low/high registers, with low 32-bit full masks and high logical page-number masks often limited to low nibbles. Width mistakes can truncate page tables or apertures.
- Status and clear fields are not self-describing enough to prove read/write semantics from this header alone. Consumers need hardware docs or established driver code before treating a field as persistent writable state.
- Power and clock-gating controls (`ATC_L2_MISC_CG`, `ATC_L2_CGTT_CLK_CTRL`, `VM_L2_CGTT_CLK_CTRL`, `UTCL2_CGTT_CLK_CTRL`) can interact with idle/busy state. Incorrect use can cause timing-sensitive hangs or missed idle transitions.
- Perf counter fields include `CLEAR`, `ENABLE`, trigger selectors, and saturation behavior. Updating them without preserving unrelated bits can corrupt profiling state for other users.

## Unresolved Cross-Chunk References

- The beginning of `VM_L2_SAW_CNTL3` is before line 7159 and must be merged with this chunk for the full register definition.
- The remainder of `UTCL2_CGTT_CLK_CTRL` is after line 9630, followed by `mmhub_utcl2_vmsharedpfdec` shared PF aperture and system-address registers.
- Earlier chunks contain file-level license/header guard material and the bulk of DAGB, EA, PCTL, L1 TLB, and earlier VMTLSP register definitions.
- Later chunks contain the rest of shared PF MMHUB registers and the file-ending guard close.
- The offset file, default-value file if any, absolute MMIO base mapping, and runtime register programming order are outside this chunk.
- Hardware-level meanings for enumerated field values such as `FLUSH_TYPE`, cache update modes, performance event selectors, ATS `STU`, and page-table depth/block-size encodings are not defined in this macro slice.
