# Chunk Research: chunk_7f2203dedebb_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h`
Line range: 1-2931

## Scope

This chunk is the first slice of a generated AMDGPU MMHUB 9.4.1 default-register header. It contains the AMD/MIT-style license, include guard opening, address-block comments, and preprocessor constants of the form `mm<REGISTER>_DEFAULT` mapping MMHUB register symbols to their hardware reset/default values.

There are no C functions, structs, enums, includes, variables, or executable statements in this range. The visible API is entirely macro-based. The chunk covers:

- Full `mmhub_dagb_dagbdec0` through `mmhub_dagb_dagbdec7` blocks, defining `mmDAGB0_*` through `mmDAGB7_*` defaults.
- Full `mmhub_ea_mmeadec0` through `mmhub_ea_mmeadec4` blocks, defining `mmMMEA0_*` through `mmMMEA4_*` defaults.
- The beginning and most of `mmhub_ea_mmeadec5`, defining `mmMMEA5_*` defaults through `mmMMEA5_SDP_VCC_RESERVE0_DEFAULT`.
- Full `mmhub_pctldec0`, L1 TLB, UTCL2 ATC/L2, VM L2 page-fault/context, shared PF/VC/HV, and performance-counter default blocks visible between the MMEA groups.

The requested range ends in the middle of `mmhub_ea_mmeadec5`; later `mmMMEA5_*` tail defaults are outside this chunk.

## APIs And Data Defined

The exported API surface is a large set of globally visible C preprocessor macros. In this line range there are 2,826 `#define` constants. They use the generated naming contract:

- `mmDAGB<N>_<REGISTER>_DEFAULT` for DAGB read/write client, virtual-channel, credit, pending, reserve, and performance defaults.
- `mmMMEA<N>_<REGISTER>_DEFAULT` for memory-addressing, DRAM/GMI/IO arbitration, address normalization/decoding, SDP, DSM, EDC, and performance defaults.
- `mmPCTL0_<REGISTER>_DEFAULT` for MMHUB power/deep-sleep, slice, save/restore, and RENG RAM defaults.
- `mmVML1*`, `mmATCL2*`, `mmVML2*`, and `mmVMSHARED*` defaults for L1/L2 virtual memory, ATC, invalidation, aperture, IOMMU/ATS, MMIO, frame-buffer, HBM, XGMI, and performance-counter registers.

Major repeated default patterns visible in this chunk include:

- DAGB blocks: 16 read clients and 16 write clients default to `0xfe5fe0f9`; read/write virtual-channel controls default to `0xff2ff082`; FIFO/pending/performance counters default mostly to zero; reserve registers default to `0xffffffff`; read/write control, GMI, burst, lazy timer, clock-gating, TLB credit, data credit, and misc credit defaults are repeated per DAGB instance.
- MMEA blocks: DRAM, GMI, and IO client-to-group, group-to-VC, lazy, CAM, page burst, priority age/queue/fixed/urgency, urgency masking, and priority quantum defaults; address-normalization base/limit/offset defaults; address-decoder bank/misc/hash/harvest defaults; repeated address decoder 0-2 chip-select, mask, configuration, column select, and row-mask defaults; SDP arbitration, priority, credits, reserves, request control, misc, latency sampling, EDC, DSM, and performance defaults.
- PCTL block: MMHUB deep-sleep defaults, slice-level DAGB busy/deep-sleep allow defaults for slices 0-4, UTCL2 and slice misc defaults, RENG execute/index/data defaults, and register-save range/exclusion defaults.
- VM blocks: L1 TLB status defaults, L1/L2 perf counter defaults, ATC L2 controls/status/cache/DSM defaults, VM L2 controls and fault/default-address registers, context control for contexts 0-15, invalidation sem/request/ack registers for engines 0-17, context page-table base/start/end low/high registers, shared aperture/MMIO/FB/HBM/XGMI settings, VF frame-buffer size offsets for VFs 0-15, IOMMU control and PCIe ATS per-VF defaults.

The constants are raw 32-bit hexadecimal values as emitted by the hardware register generator. The header does not define the corresponding register offsets, field masks, shifts, legal enum values, access types, or sequencing rules.

## Control Flow

There is no local runtime control flow. Inclusion of this header only makes macros available to C translation units.

Expected consuming flow outside this chunk is:

1. Include this default header alongside the matching MMHUB 9.4.1 offset and shift/mask headers.
2. Select a register address macro from `mmhub_9_4_1_offset.h`.
3. Use a `mm*_DEFAULT` macro as a reset comparison value, register table initializer, or default programming value in AMDGPU MMHUB bring-up, reset, diagnostics, or register dump paths.
4. Use matching shift/mask definitions when code needs to interpret or modify individual fields rather than treating these defaults as opaque register words.

This chunk itself does not perform MMIO reads or writes and does not encode loops, conditionals, polling, interrupt handling, or fault handling.

## State And Data Effects

The chunk has no storage and directly changes no software or hardware state. Its constants describe the expected default state of several MMHUB hardware blocks:

- DAGB request dispatch, read/write clients, TLB/virtual-channel credits, pending signals, FIFO state, and performance counters.
- MMEA DRAM/GMI/IO arbitration, address normalization, address decoding, hashing, harvesting, SDP routing, EDC/DSM, and performance state.
- MMHUB power/deep-sleep controls, per-slice deep-sleep permissions, RENG RAM access defaults, and save/restore register ranges.
- L1/L2 VM translation, ATC L2, fault reporting, dummy/default page fault behavior, context control and page-table bounds, TLB invalidation engines, shared aperture layout, IOMMU/ATS virtualization controls, and performance counters.

If consumer code uses these macros to program hardware, the data effects are external to this header and depend on the MMIO write sites. A wrong default value can silently alter memory translation, address decode, arbitration, clock/power behavior, or virtualization/fault reporting.

## Dependencies

- The direct language dependency is the C preprocessor and include-guard convention `_mmhub_9_4_1_DEFAULT_HEADER`.
- The constants depend on AMD MMHUB 9.4.1 generated register metadata; semantic correctness cannot be inferred from the macro names alone.
- Consumers need companion generated headers in the same directory, especially `mmhub_9_4_1_offset.h` for register addresses and `mmhub_9_4_1_sh_mask.h` for bitfield packing/decoding.
- The file shares macro names such as `mmDAGB0_RDCLI0_DEFAULT` with other MMHUB default headers for different ASIC/IP versions. Include selection must be ASIC-specific to avoid conflicting definitions or programming a register set with defaults from the wrong MMHUB revision.
- Runtime dependencies are indirect: AMDGPU MMHUB initialization, VM, fault, reset, power-management, and diagnostic code may consume these macros through generated register tables or explicit register helper calls.

## Risks And Invariants

- This is generated hardware interface data. Small numeric edits are high risk because they may compile cleanly while changing MMIO programming semantics.
- Macro spelling is part of the API. Renaming, normalizing, or deduplicating the repeated `mmDAGB<N>`, `mmMMEA<N>`, context, engine, slice, or VF families can break generated consumers.
- The repeated instance patterns are intentional. DAGB0-7 are mostly symmetric, MMEA0-5 are mostly symmetric, contexts 0-15 and invalidation engines 0-17 are explicit macro families, and per-VF ATS/FB defaults are explicit. Consumers may rely on these generated names rather than arrays.
- Many defaults are zero, but zeros are not necessarily "unused"; they can represent reset state for page-table addresses, apertures, invalidation semaphores, fault addresses, and perf counters.
- Full-word values such as `0xffffffff`, `0xfffffffe`, `0xfffff000`, and packed patterns such as `0x87654321`, `0xa9876543`, `0xe4e4e4e4`, `0x3f3f3f3f`, and `0x7f7f7f7f` should be treated as hardware-specified bit patterns, not formatting noise.
- This default header does not prove whether a register is safe to write. Some registers represented here look like status, counters, pending flags, acknowledgements, or performance results; consumers must consult access semantics from other generated metadata or hardware docs before writing a default value.
- The include guard opens in this chunk but does not close here, because the file continues beyond line 2931.

## Unresolved Cross-Chunk References

- Lines after 2931 continue the `mmhub_ea_mmeadec5` block. The current chunk ends at `mmMMEA5_SDP_VCC_RESERVE0_DEFAULT`; `mmMMEA5_SDP_VCC_RESERVE1_DEFAULT`, `mmMMEA5_SDP_VCD_RESERVE*`, `mmMMEA5_SDP_REQ_CNTL_DEFAULT`, `mmMMEA5_MISC_DEFAULT`, latency sampling, performance counter, EDC/DSM, and later MMEA5 tail defaults begin in the next chunk.
- The remainder of the source file after MMEA5 is not visible here, so this report cannot cover later address blocks, the include-guard closing line, or any final generated metadata.
- The matching `mmhub_9_4_1_offset.h` and `mmhub_9_4_1_sh_mask.h` are outside this chunk. They are needed to map these default words to offsets and fields.
- Consumer call sites are outside this chunk. This report cannot determine which of these defaults are actively used by AMDGPU initialization versus only carried as generated reference data.
