# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_offset.h

Source group: `group-001494-b876d405ab78`
Grouped report: `Docs/researches/groups/group-001494-b876d405ab78_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_offset.h`

Purpose: register-offset map for AMD `mmhub` version `3_0_1`. It is a pure preprocessor header: each `reg...` macro names an MMIO register offset, and each paired `..._BASE_IDX` macro supplies the index used by the driver’s register-addressing scheme. The file is part of the hardware-facing ABI layer for this ASIC block.

Important symbols/configuration:
- `mmhub_dagbdec` (`base address: 0x68000`): dense `regDAGB0_*` namespace for read/write client interfaces, VC controls, burst/lazy timers, credits, pending-state observability, clocks, perf counters, and SDP controls.
- `mmhub_pctldec` (`0x68e00`): `regPCTL_*` power/deepsleep, slice config, register-save, and perf/status controls.
- `mmhub_l1tlb_*` blocks (`0x69600+`): `regMMMC_VM_MX_L1_TLB*`, `regMMMC_VM_MX_L1_TLS0_*`, L1 perf counters, protection fault, invalidate, and IOMMU-fault status/address registers.
- `mmhub_mmutcl2_*` blocks (`0x69b00+`): `regMM_ATC_L2_*`, `regMMVM_L2_*`, `regMMVM_CONTEXT*_*`, `regMMVM_INVALIDATE_ENG*_*`, shared VM aperture/system-memory registers, ATS/IOMMU/translation-assist controls, and multiple perf-counter groups.
- Repeated `LO32`/`HI32` pairs encode 64-bit addresses and counters. Long enumerations like `CONTEXT0..15`, `INVALIDATE_ENG0..17`, and `TLS0_START/END_ADDR0..37` are manually flattened into macros rather than arrays.

Dependencies/integration role:
- This header depends only on the C preprocessor and a consumer that knows how to combine block base addresses with these offsets.
- It does not define field masks, structs, or access helpers; those must come from other code. Its role is to provide the authoritative numeric offsets for MMIO programming, status polling, fault decoding, and performance instrumentation for `mmhub_3_0_1`.

Risks:
- Version-coupling is strict: using these offsets with a different MMHUB generation would silently target the wrong registers.
- No type safety: all symbols are integer macros, so mixing blocks or confusing `LO32`/`HI32` pairs is easy.
- Large repetitive ranges increase maintenance/review risk, especially around off-by-one errors, skipped reserved slots, or accidental misuse of similarly named context/invalidation registers.
- `BASE_IDX` is uniformly `1` in the visible file, so callers must still understand the surrounding addressing convention rather than assuming the offset alone is sufficient.

Study notes:
- Treat the `addressBlock` comments as the primary structure; each block corresponds to a functional hardware subunit.
- For understanding behavior, group symbols by workflow: DAGB request flow, power/deepsleep, L1 translation/faults, L2 VM/cache control, per-VMID context tables, invalidate engines, then perf counters.
- The header appears machine-generated from register descriptions; the naming is systematic and usually exposes hardware intent directly.
