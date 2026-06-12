# Chunk Research: chunk_20a77d2862aa_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`
Line range: 2479-4978

## Scope

This chunk is a generated-style slice of the AMD MMHUB 9.4.1 register offset header. It contains C preprocessor register address constants only: no functions, structs, enums, storage definitions, includes, conditional compilation, or include-guard boundaries are visible in this range.

The slice defines 2,428 macros: 1,214 register offset macros and 1,214 companion `_BASE_IDX` macros. Almost every `_BASE_IDX` value is `1`; the visible exceptions are `mmMC_VM_XGMI_LFB_CNTL_BASE_IDX` and `mmMC_VM_XGMI_LFB_SIZE_BASE_IDX` at lines 4433 and 4435, both set to `0`.

The chunk starts mid-register pair: line 2478, just before this chunk, defines `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS01`, while line 2479 in this chunk defines only its `_BASE_IDX`. It ends mid-register pair as well: line 4978 defines `mmDAGB6_RDCLI_OARB_PENDING`, and its `_BASE_IDX` appears at line 4979 outside this chunk.

## APIs And Data Defined

The exported API is macro-only. Consumers include this header to obtain MMIO register offsets, then pair the offsets with `_BASE_IDX` selectors in SOC15-style register access helpers.

Visible macro convention:

- `mm<REGISTER>` gives the register offset within the selected MMHUB register base.
- `mm<REGISTER>_BASE_IDX` gives the base segment selector for the matching register offset.
- Address-block comments group generated offsets by hardware decoder block and document the physical block base address.

Major visible address blocks and register families:

- Tail of `mmhub_ea_mmeadec2` from lines 2479-2713. The range finishes MMEA2 address decode registers for `ADDRDEC0`, then covers `ADDRDEC1` and `ADDRDEC2` base addresses, masks, address config/select, column select, row/rank-map select, global address normalization, IO client/group maps, read/write priority controls, SDP arbitration and priority controls, latency/perf counter registers, EDC counters, DSM controls, clock gating, error state, and `ADDRDEC_SELECT`.
- Complete `mmhub_ea_mmeadec3` block at lines 2716-3183. This mirrors the MMEA2 shape for MMEA3, including DRAM and GMI client-to-group maps, priority/quantum controls, address normalization base/limit/offset triplets, DRAM/GMI hash and harvest controls, three address decoder windows, IO/SDP arbitration, latency/perf counters, EDC, DSM, clock gating, errors, and address decoder selection.
- Complete `mmhub_ea_mmeadec4` block at lines 3186-3653. This repeats the same memory-extender address and arbitration register pattern for MMEA4.
- `mmhub_pctldec0` at lines 3656-3831. This block exports PCTL power/deepsleep and register-save controls: MMHUB deepsleep controls and overrides, per-slice DAGB/DS busy and allow bits for slices 0-4, UTCL2 and slice RENG controls, RENG RAM index/data pairs, and STCTRL register-save plus exclusion-set registers for UTCL2 and slices 0-4.
- `mmhub_l1tlb_vml1dec`, `mmhub_l1tlb_vml1pldec`, and `mmhub_l1tlb_vml1prdec` at lines 3834-3873. These expose L1 TLB status registers 0-7 and L1 performance counter configuration/result registers.
- `mmhub_utcl2_atcl2dec` at lines 3876-3913. This exports ATC L2 control, cache data/status, cache invalidation/debug, miscellaneous status, memory power, clock gating, DSM, and group real-time-class registers.
- `mmhub_utcl2_vml2pfdec` at lines 3916-3973. This exports VM L2 control/status, dummy page fault control/address, protection fault control/status/address/default address, identity aperture and physical offset registers, real-time group, bank selection, parity, and clock gating controls.
- `mmhub_utcl2_vml2vcdec` at lines 3976-4383. This is the largest VM context section in the chunk. It defines context 0-15 control registers, context page-table range protection, VM invalidate request/ack/status/type registers for engines 0-17, per-engine address-range registers, and context 0-15 page table base/start/end address low/high pairs.
- `mmhub_utcl2_vmsharedpfdec`, `mmhub_utcl2_vmsharedvcdec`, and `mmhub_utcl2_vmsharedhvdec` at lines 4386-4585. These shared VM blocks cover NB MMIO/PCI/window registers, frame-buffer and system aperture settings, cacheable DRAM and local HBM windows, XGMI LFB controls, AGP aperture, L1 TLB shared control, per-VF FB size offsets, IOMMU controls, MARC base/relocation/length windows, PCIe ATS controls including VF controls, clock gating, active function ID, and XGMI GPUIOV enable.
- Performance counter blocks at lines 4588-4633. These define ATC L2 perf counter result registers and config/result controls, plus VM L2 perf counter config/result registers.
- Complete `mmhub_dagb_dagbdec5` block at lines 4636-4889. This block exports DAGB5 read and write client registers, read/write control paths, GMI/address/data DAGB routing controls, burst and lazy-timer controls, L1TLB/ATCVM clock gating, VC0-VC7 controls, TLB/data/misc credits, pending-state registers, DBUS pending registers, FIFO full/empty state, perf counters, and reserved offsets 0-13.
- Beginning of `mmhub_dagb_dagbdec6` at lines 4892-4978. The visible part covers DAGB6 read clients 0-15, read control, GMI/address DAGB controls, burst/lazy timers, clock gating, VC0-VC7 controls, TLB credit, and the first read-client pending registers through `mmDAGB6_RDCLI_OARB_PENDING`.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated register-map order: address-block comments introduce a block, followed by monotonically advancing offset macros and their immediate `_BASE_IDX` companions.

Driver control flow is affected indirectly. Runtime code can use these macros to compute register addresses for MMHUB programming, diagnostics, power management, page-table setup, TLB invalidation, fault handling, performance counters, and DAGB traffic/credit controls. Any branch or loop over instances would live in consuming AMDGPU code, not in this header.

## State Model

The chunk models hardware register state as compile-time constants. It does not allocate or mutate software state.

Important state domains represented by the offsets:

- MMEA2/MMEA3/MMEA4 memory-extender state: DRAM/GMI routing, address normalization, address decode windows, hash/harvest configuration, arbitration, priorities, EDC, DSM, and error counters.
- PCTL state: deepsleep, power-gating ignore controls, slice and UTCL2 register-save state, RENG controls, and associated save-exclusion registers.
- VM and TLB state: L1/L2 TLB status, context controls, page-table base/start/end ranges, invalidation engines, protection fault capture, dummy page fault capture, cache parity, IOMMU, ATS, and shared aperture windows.
- Performance state: ATC L2, VM L1, VM L2, MMEA, and DAGB performance counter configuration/result offsets.
- DAGB state: read/write client assignment, VC controls, pending queues, FIFO fullness, credits, snoop overrides, and reserved DAGB offsets.

The two visible base-index `0` macros for `mmMC_VM_XGMI_LFB_*` differ from the dominant base-index `1` pattern. This may indicate that those XGMI LFB registers are accessed through a different base segment than the surrounding shared VM registers.

## Dependencies And Consumers

This file depends only on the C preprocessor. There are no visible includes in this chunk, but the file-level include guard appears before this line range.

Likely consumers are AMDGPU MMHUB 9.4.1 initialization, VM, fault, debug, power-management, and register-table code that include generated ASIC register headers. In typical AMDGPU register access, offset headers like this are paired with matching bitfield headers such as `mmhub_9_4_1_sh_mask.h` and helper macros that combine a base index and an offset into an MMIO address.

The register names reference hardware domains whose behavior is defined outside this chunk: MMHUB EA/MMEA blocks, PCTL, VML1/VML2, ATCL2, shared VM aperture logic, IOMMU/ATS, XGMI, GPUIOV, and DAGB. This chunk provides numeric addresses only, not field layouts or semantic constraints.

## Risks

- Because this is generated register-map data, a wrong numeric offset or `_BASE_IDX` value would compile cleanly but could direct driver reads/writes to the wrong hardware register.
- The line range begins and ends in the middle of macro pairs. Chunk-local validation that assumes every offset has a visible `_BASE_IDX` companion, or vice versa, would report false positives at lines 2479 and 4978.
- The repeated MMEA3/MMEA4 and DAGB5/DAGB6 instance patterns are easy to mechanically compare, but small intentional deviations may be meaningful hardware differences. Deduplicating or refactoring this generated header would be risky.
- Reserved macros such as `mmDAGB5_RESERVE0` through `mmDAGB5_RESERVE13` expose addresses without semantic field names. Consumers should avoid treating them as stable functional controls unless the hardware spec or adjacent generated mask header gives meaning.
- The two base-index `0` XGMI LFB definitions are outliers inside a base-index `1` region. Any code assuming a single base index for the whole visible shared VM section could address those registers incorrectly.

## Unresolved Cross-Chunk References

- The `mmhub_ea_mmeadec2` block starts before this chunk at line 2246, and the first visible macro in this chunk is only the `_BASE_IDX` half for `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS01`; its offset macro is at line 2478.
- Earlier MMEA2 registers before line 2479 are needed to understand the complete MMEA2 DRAM/GMI/address-normalization layout and to compare MMEA2 fully against MMEA3/MMEA4.
- The file-level header guard, copyright, and opening `mmhub_dagb_dagbdec0` through earlier DAGB/MMEA blocks are outside this chunk.
- The `mmhub_dagb_dagbdec6` block continues after line 4978 with `mmDAGB6_RDCLI_OARB_PENDING_BASE_IDX`, `mmDAGB6_RDCLI_OSD_PENDING`, write-client registers, write controls, credits, perf counters, and reserves. A full DAGB6 analysis requires the next chunk.
- Matching shift/mask definitions for the visible registers are not present here. Field-level semantics must be resolved from the corresponding MMHUB 9.4.1 mask header or hardware documentation.
