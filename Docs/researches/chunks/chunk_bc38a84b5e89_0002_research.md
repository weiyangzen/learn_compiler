# Chunk Research: chunk_bc38a84b5e89_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`
Line range: 2375-4754

## Scope

This chunk is a middle slice of the generated AMDGPU MMHUB 4.1.0 shift/mask header. It contains preprocessor constants only: no functions, structs, enums, inline helpers, or executable C statements are defined here.

The chunk starts inside the `DAGB1_RDCLI0` register field list, continues through the rest of the visible DAGB1 read-client/read-address/SDP definitions, then covers three address blocks: `mmhub_pctldec`, `mmhub_mmutcl2_mmvmsharedpfdec`, and the start of `mmhub_mmutcl2_mmvml2pfdec`. It ends inside the `MMVM_L2_MM_GROUP_RT_CLASSES` mask list; the final masks for groups 29-31 and later MMVM L2 registers are outside this requested range.

## APIs And Data Defined

- Public API surface is a generated set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,172 `#define` lines: 1,096 visible shift constants and 1,076 visible mask constants. The mismatch is caused by the requested line boundaries cutting through `DAGB1_RDCLI0` at the start and `MMVM_L2_MM_GROUP_RT_CLASSES` at the end.
- These macros are field metadata for companion register offset macros in `mmhub_4_1_0_offset.h`, for example `regMMVM_L2_PROTECTION_FAULT_CNTL`, `regMMMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_LSB`, and `regDAGB1_RDCLI*`.
- Consumers normally access them through token-pasting helpers such as `REG_SET_FIELD(value, MMVM_L2_PROTECTION_FAULT_CNTL, FIELD, new_value)` or `REG_GET_FIELD(value, REGISTER, FIELD)`, where the helper expands to the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.

Major visible register families include:

- `DAGB1_RDCLI0` through `DAGB1_RDCLI23`: read-client virtual-channel selection, TLB-credit checks, urgency thresholds, maximum/minimum bandwidth controls, OSD limiter enable, and max outstanding request fields. `DAGB1_RDCLI0` is incomplete in this chunk because its first shift fields are in the previous chunk.
- DAGB1 read datapath controls: `DAGB1_RD_CNTL`, `DAGB1_RD_IO_CNTL`, `DAGB1_RD_GMI_CNTL`, `DAGB1_RD_ADDR_DAGB`, clock-gating controls, max-burst and lazy-timer fields for clients 0-23, per-VC credit/enable/urgent fields, IO/GMI VC controls, TLB credit, pending/busy status words, FIFO/credit status, reserves, and performance counters.
- DAGB1 SDP controls: bandwidth control, priority override, read priority, client-to-SDP VC mapping, enable/credits, tag and VCC reserve controls, request behavior, always-on link manager controls, arbitration, clock-gating, and latency sampling fields.
- `mmhub_pctldec` power/control block: `PCTL_CTRL`, MMHUB deep-sleep masks and overrides, per-slice deep-sleep allow/busy/misc fields, register-engine execution and RAM index/data fields, state-control register save ranges and exclusions, PCTL status, performance counters, and reserved word/byte/bit fields.
- `mmhub_mmutcl2_mmvmsharedpfdec` shared VM/aperture block: NB MMIO base/limit, PCI control/arbitration, top-of-DRAM fields, frame-buffer offset, system aperture default address fields, steering, virtual reset request, cacheable/local memory aperture ranges, local FB lock, MMUTCL2 clock/busy controls, active VF/PF function ID, harvested group bypass, and group returned-fault status.
- `mmhub_mmutcl2_mmvml2pfdec` L2 VM block start: L2 cache controls, invalidate/cache controls, L2 status and parity indicators, dummy-page fault controls and address fields, invalidate control, protection fault controls/status/address/default-address fields, identity aperture and physical offset fields, L2 control 4, and the start of MM group real-time class bits.

## Control Flow

There is no direct runtime control flow in this header slice. All behavior is indirect through compiled register access code.

The typical consuming flow is:

1. A MMHUB 4.1.0 implementation includes `mmhub_4_1_0_offset.h` and this shift/mask header.
2. Driver code reads or constructs a 32-bit MMIO register value using `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, or related SOC15 helpers.
3. Field helpers paste a register token and field token into this chunk's `__SHIFT` and `_MASK` macro names.
4. The helper clears, extracts, or inserts the field value with the mask and shift.

The directly visible consumer is `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_1_0.c`, which includes this header and uses `MMVM_L2_PROTECTION_FAULT_CNTL2` and `MMVM_L2_PROTECTION_FAULT_CNTL` fields while programming active page migration read retry and default protection-fault handling.

## State And Data Effects

- This chunk has no mutable state and performs no reads or writes by itself.
- Its constants define how driver code interprets and modifies MMHUB hardware register state.
- DAGB1 definitions affect read-request routing and scheduling state when consumed: virtual-channel assignment, request urgency, per-client bandwidth limits, outstanding limits, burst/lazy timing, TLB-credit behavior, SDP request flow, arbitration, and performance counter setup.
- PCTL definitions affect power-management and deep-sleep state when consumed: MMHUB power gating, deep-sleep request/override masks, interlock/fence status, register-engine operation, saved-register ranges, and performance counter configuration.
- MMVM shared definitions affect memory-aperture and virtualization state: MMIO windowing, top-of-DRAM, FB offset, system aperture default address, VF/PF reset and active function IDs, local/cacheable aperture ranges, clock-gating busy behavior, harvested groups, and group fault status.
- MMVM L2 definitions affect address-translation cache and fault-handling state: L2 cache enable/partitioning, TLB/L2 invalidation policy, dummy-page behavior, protection-fault interrupt routing, crash-on-fault policy, fault status decoding, fault/default addresses, and identity mapping aperture fields.

## Dependencies

- Companion offset header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_offset.h` supplies the `reg*` register offsets and base indexes for the field names in this chunk.
- Direct implementation consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_1_0.c` includes this header and programs MMHUB VM/aperture/protection-fault registers.
- Field helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD` depend on the exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` spelling.
- SOC15 MMIO access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET` depend on the offset header for register addresses and on this header for field packing/unpacking.
- Closely related generated MMHUB versions, such as `mmhub_3_0_2_sh_mask.h`, show similar field layouts, but this file is the specific MMHUB 4.1.0 ABI contract and should not be treated as interchangeable.

## Risks And Invariants

- The key invariant is generated-register-map fidelity. Any numeric shift or mask change can silently alter the wrong hardware bits while still compiling.
- Macro names are API. Token-pasting consumers require exact register and field spelling, including the double-underscore convention and `_MASK`/`__SHIFT` suffixes.
- Shift and mask pairs must stay consistent. A field helper assumes the mask covers the bit range beginning at the paired shift.
- Whole-register masks such as `0xFFFFFFFFL` are intentional for busy/status/address fields and should not be narrowed by cleanup tools.
- Repeated register shapes are intentional: `DAGB1_RDCLI0-23`, max-burst/lazy-timer groups, VC controls, deep-sleep bitmaps, slice0/slice1 controls, register-save ranges, reserved registers, and performance counters all repeat patterned fields.
- Some fields are security or fault-policy sensitive. Incorrect MMVM protection-fault bits can change whether invalid accesses redirect to a dummy/default page, interrupt, or crash on retry/no-retry faults.
- SR-IOV behavior depends on higher-level code avoiding PF-only registers for VFs; this chunk only exposes field positions and cannot encode access policy.
- Power-management fields in PCTL can affect deep-sleep, power-gating, interlocks, and register-save/restore behavior. Incorrect masks can cause hangs, lost state, or impossible idle/power transitions.
- The requested range is not a syntactically complete logical section: it starts and ends inside register field groups, so chunk-local pair/count checks must account for adjacent chunks.

## Unresolved Cross-Chunk References

- Lines before 2375 contain the opening license/include guard, the beginning of `mmhub_dagb_dagbdec`, all DAGB0 definitions, and the first `DAGB1_RDCLI0` fields (`VIRT_CHAN`, `CHECK_TLB_CREDIT`, and `URG_HIGH`) that pair with masks visible in this chunk.
- Lines after 4754 contain the remaining `MMVM_L2_MM_GROUP_RT_CLASSES` masks for groups 29-31 plus subsequent MMVM L2 definitions such as reserved client-ID bank selection and cache parity controls.
- The full semantics of many DAGB1 fields depend on the companion offset header's register addresses and on the code paths that actually program read clients, SDP arbitration, power control, and MMVM L2 state.
- `mmhub_v4_1_0.c` exposes some MMVM protection-fault usage, but no complete DAGB1 or PCTL programming flow is visible in this chunk alone.
- Hardware reset/default values, allowed field encodings, and generated-source provenance are not present in this header slice; they remain external to the chunk.
