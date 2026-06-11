# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_offset.h

Source group: `group-001496-60f5ab2eccc9`
Grouped report: `Docs/researches/groups/group-001496-60f5ab2eccc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_offset.h`

Purpose: generated register-offset header for AMD MMHUB 3.3.0 hardware blocks. It contains only `#define` constants mapping symbolic register names to per-block offsets, plus matching `*_BASE_IDX` values, and serves as an address catalog for lower-level MMIO/register-access code elsewhere in the DRM AMD driver.

Important symbols/configuration: the file is organized by commented `addressBlock` and `base address` groups, which are the real structure here. Major groups visible are `mmhub_dagbdec` (DAGB read/write client, VC, credit, pending-state, SDP, and perf registers), `mmhub_pctldec` (power/deepsleep and register-save control), L1 TLB status/perfcounter blocks, MMU TCL2/ATC/L2 VM control blocks, per-context VM page-table programming (`regMMVM_CONTEXT{0..15}_*`), invalidate engines (`ENG0..17` request/ack/range/semaphore registers), fault/status registers, and several perf-counter blocks. The repeated `*_LO32` / `*_HI32` pairs show that many programmed addresses and counters are 64-bit values split across registers. Every symbol has `BASE_IDX 1`, implying consumers combine these offsets with an external base-indexed register access scheme rather than using absolute addresses directly.

Dependencies: this header is standalone and has no code-level dependencies beyond the C preprocessor, but it is clearly coupled to companion AMD register definition headers that supply bitfields/masks and to driver code that knows how to convert these offsets plus block base addresses into actual MMIO transactions. The naming convention indicates tight dependence on ASIC-version-specific register programming paths.

Integration role: this file is part of the ABI between driver source and hardware documentation/register-generation tooling. It enables ASIC-specific code to program MMHUB features such as VM contexts, TLB invalidation, ATC/L2 cache behavior, protection fault handling, IOMMU/ATS controls, deep sleep/power gating, and performance monitoring without hardcoding raw numeric offsets in C sources.

Risks: correctness is entirely data-driven, so a wrong generated offset, wrong block grouping, or accidental cross-ASIC reuse would silently program the wrong register. The dense, repetitive layout makes human review difficult, especially for near-identical sequences like context/page-table registers and invalidate-engine ranges. The split-address registers also create an ordering/consistency risk for consumers if low/high halves are not written or read carefully. Because only offsets are present here, misuse of `BASE_IDX` semantics is another integration hazard.

Study notes: treat this as a lookup table, not logic. Read it by block rather than linearly. For understanding MMHUB behavior, the most informative clusters are `regMMVM_L2_*` for L2 VM control/fault handling, `regMMVM_CONTEXT*_*` for per-VMID page tables/apertures, `regMMVM_INVALIDATE_ENG*_*` for TLB shootdown flow, `regMM_ATC_L2_*` for ATC behavior, and `regPCTL_*` for power/deepsleep sequencing. The `addressBlock` comments and base-address annotations are the main clues for mapping symbolic names to hardware subsystems.
