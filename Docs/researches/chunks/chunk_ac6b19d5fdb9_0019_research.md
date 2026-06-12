# Chunk Research: chunk_ac6b19d5fdb9_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 42655-45068

## Scope

This chunk is the final generated-style slice of the AMD MMHUB 9.4.1 shift/mask register header. It contains C preprocessor constants only: register-field `__SHIFT` values, register-field `_MASK` values, address-block comments, and the closing `#endif`. There are no functions, structs, enums, includes, or runtime statements.

The range defines 2,049 macros: 1,023 shift constants and 1,026 mask constants. It starts mid-register, with the final three `VML2PF1_VM_L2_CNTL` mask constants carried over from the previous chunk, then covers the remainder of the file through the final `VML2PR1` performance-counter register fields.

## APIs And Data Defined

The exported API is a large set of preprocessor symbols using the generated naming contract `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Driver code and register helper macros can token-paste these names with matching offset constants from `mmhub_9_4_1_offset.h`.

Major register families in this chunk:

- `VML2PF1_VM_L2_*`: L2 cache and VM walker control/status fields, including L1/L2 invalidation controls, L2 cache partition/update/effective-size controls, busy/parity status bits, dummy-page fault controls and addresses, protection-fault control/status/address/default-address fields, identity aperture ranges, identity physical offsets, RT class mapping, reserved CID bank selection, cache parity control, and L2 clock-gating controls.
- `mmhub_utcl2_vml2vcdec:1` / `VML2VC1_VM_*`: virtual-context controls for contexts 0-15, context disable bits for 16 contexts, invalidation engine semaphore/request/ack/address-range fields for engines 0-17, and page-table base/start/end address pairs for contexts 0-15.
- `mmhub_utcl2_vmsharedpfdec:1` / `VMSHAREDPF1_*`: PF-visible shared aperture and memory-top registers, MMIO base/limit, PCI control/arbitration, top-of-DRAM and TOM2 fields, framebuffer offset, system-aperture default address fields, steering, virtual reset request bits, memory power light-sleep setup/hold, cacheable DRAM aperture, local HBM aperture, local HBM lock, XGMI LFB region/size, and cacheable DRAM enable.
- `mmhub_utcl2_vmsharedvcdec:1` / `VMSHAREDVC1_*`: shared virtual-context framebuffer, AGP, system aperture, and MX L1 TLB control fields.
- `mmhub_utcl2_vmsharedhvdec:1` / `VMSHAREDHV1_*`: hypervisor/SR-IOV controls for VF framebuffer size/offset registers, IOMMU controls, MARC base/relocation/length ranges, PCIe ATS controls for PF and VFs 0-15, UTCL2 clock-gating controls, active function ID, and XGMI GPU IOV enables for PF and VFs 0-15.
- `mmhub_utcl2_atcl2pfcntrdec:1` and `mmhub_utcl2_atcl2pfcntldec:1`: ATC L2 performance counter result and control fields, including low/high counter words, compare value, event select start/end, mode, enable, clear, result select, triggers, global enable/clear, and stop-on-saturate.
- `mmhub_utcl2_vml2pldec:1` and `mmhub_utcl2_vml2prdec:1`: VM L2 performance counter control fields for counters 0-7 and result fields for the selected counter.

The repeated context and engine blocks are part of the public macro surface. For example, `VML2VC1_VM_CONTEXT0_CNTL` through `VML2VC1_VM_CONTEXT15_CNTL` share a field layout, while invalidation engines 0-17 share semaphore/request/ack/address-range layouts. Exact numbering and spelling matter because helper macros do not discover these fields structurally.

## Control Flow

There is no local runtime control flow. The file never branches, loops, calls functions, or accesses memory. Its constants affect compiled control flow only indirectly through consumers that program or decode MMHUB registers.

Typical downstream flow is:

1. An MMHUB 9.4.1 implementation includes the offset header for register addresses and this shift/mask header for field layout.
2. Register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or SOC15-style macros combine a register token and field token into these generated macro names.
3. Driver code builds 32-bit MMIO values for L2 cache control, VM context setup, TLB/cache invalidation, aperture programming, SR-IOV/HV setup, ATS control, or performance-counter setup.
4. Hardware interprets the programmed bits according to these field positions and masks; status and counter reads are decoded by the same constants.

For invalidation, the visible macro families encode a multi-register handshake shape: per-engine semaphore fields, request fields carrying VMID bitmaps and flush options, acknowledgement fields, and optional address-range registers.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its state impact is contractual: it describes how 32-bit hardware register values are packed.

Hardware state represented by this chunk includes:

- VM L2 cache enablement, invalidation mode, cache size/partition behavior, parity reporting/injection-related controls, and clock-gating overrides.
- Protection-fault interrupt/default behavior, retry/no-retry interrupt selection, crash-on-fault bits, fault status fields, and recorded logical/default physical page addresses.
- Per-context VM enablement, page-table depth and block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute faults.
- Per-context page-table base, start, and end address registers split into low 32-bit and high nibble fields.
- Per-engine invalidation request, acknowledgement, semaphore, and address-range state for 18 invalidation engines.
- PF/shared physical apertures, system/AGP/framebuffer ranges, HBM/local memory windows, cacheable DRAM apertures, XGMI local framebuffer settings, and memory power timing fields.
- Hypervisor-visible SR-IOV and GPU IOV state, including VF framebuffer size/offset registers, active function ID, VF/PF XGMI enable bits, ATS enable bits, and MARC window definitions.
- ATC L2 and VM L2 performance-monitor state, including counter selection, event range, modes, trigger conditions, saturation behavior, and 48-bit counter/compare values split over low/high registers.

Incorrect constants here would not corrupt process memory by themselves, but they can make consumer code program the wrong hardware bits. In this range, that could break VM context isolation, address translation invalidation, fault reporting, SR-IOV partitioning, aperture setup, ATS behavior, or performance-counter diagnostics.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` supplies the matching `mm...` register addresses and base-index constants for these field layouts.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies reset/default values for many same-named registers, such as `mmVML2PF1_VM_L2_CNTL2_DEFAULT`, `mmVML2VC1_VM_CONTEXT0_CNTL_DEFAULT`, `mmVMSHAREDHV1_MC_VM_XGMI_GPUIOV_ENABLE_DEFAULT`, and performance-counter defaults.
- AMDGPU register helper macros outside this header provide the token-pasting and masking mechanics used by runtime code. This header only exposes masks and low-bit shifts; it does not expose absolute MMIO addresses or helper functions.
- Adjacent MMHUB 9.4.1 chunks define earlier address blocks and the beginning of `VML2PF1_VM_L2_CNTL`. This chunk starts after most of that register's shifts/masks and therefore depends on the prior chunk for the complete `VML2PF1_VM_L2_CNTL` field list.
- Sibling ASIC-generation headers contain similar VM L2, shared VM, HV, ATS, and performance-counter families. They are useful for comparison, but consumers must use the MMHUB 9.4.1 offsets and masks together.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can silently alter adjacent VM, fault, aperture, SR-IOV, ATS, invalidation, or performance-counter fields.
- Macro spelling is API. Token-pasting consumers depend on exact register and field names, including context numbers, invalidation engine numbers, VF indices, and suffixes such as `_LO32`, `_HI32`, `_LSB`, `_MSB`, `_LO`, and `_HI`.
- Repeated layouts must remain aligned across instances. The context 0-15, invalidate engine 0-17, VF 0-15, MARC 0-3, and performance-counter 0-7 blocks are highly regular; generator or manual drift in a single instance would compile cleanly but target the wrong hardware bit.
- Register address pairing is mandatory. These symbols are only field layouts and must not be mixed with offsets from another MMHUB generation or another register instance.
- The chunk includes both control and status fields. Callers must preserve register-specific read/write semantics from hardware documentation and runtime code; this header does not indicate whether a bit is write-one-to-clear, read-only, sticky, privileged, or destructive.
- Broad all-bit masks such as `0xFFFFFFFFL` and dense VF/VMID bitmaps need correct integer width handling in consumers. The generated constants use an `L` suffix, so cross-architecture code should continue to use the existing register helper APIs rather than ad hoc signed arithmetic.
- The final `#endif` closes the header include guard, but the opening guard and most include-level context are outside this chunk.

## Unresolved Cross-Chunk References

- Lines before 42655 define the start of `VML2PF1_VM_L2_CNTL`; this chunk contains only its trailing masks for `CONTEXT1_IDENTITY_ACCESS_MODE`, `IDENTITY_MODE_FRAGMENT_SIZE`, and `L2_PTE_CACHE_ADDR_MODE`.
- Earlier chunks define the preceding `ATCL2_1` and other MMHUB address blocks. This final chunk continues from those generated blocks into `mmhub_utcl2_vml2pfdec:1`, `vml2vcdec:1`, shared PF/VC/HV blocks, and performance-counter blocks.
- Runtime users of these macros are outside this slice. A complete file-level analysis needs the matching offset/default headers and MMHUB 9.4.1 implementation files to determine which fields are actively programmed, only decoded, or unused.
- The chunk ends with the file-level `#endif`, so there is no following source chunk. Any unresolved symbols after this point are dependencies in other headers or C files, not later parts of this header.
