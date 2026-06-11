# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_offset.h

Source group: `group-001490-b8be09bcfc0a`
Grouped report: `Docs/researches/groups/group-001490-b8be09bcfc0a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_offset.h`

Purpose: this is a pure register-offset definition header for AMD MMHUB 2.0.0 hardware blocks. It exports `#define` constants mapping symbolic register names to MMIO word offsets, grouped by hardware sub-block via `addressBlock` comments and base-address annotations. There is no executable logic, only ABI-like register numbering that driver code can consume for low-level register read/write sequences.

Important symbols/configuration: every register appears as a pair like `mmFOO ...` and `mmFOO_BASE_IDX`, with all visible `BASE_IDX` values set to `0`. Major groups are:
- `mmDAGB0_*` at base `0x68000`: dense read/write client, burst, lazy-timer, VC, credit, pending-state, snoop override, FIFO/fullness, and perf-counter registers for the DAGB path.
- `mmMMEA0_*` at base `0x68400`: DRAM/IO arbitration, client-to-group and group-to-VC mapping, priority/urgency/quantum knobs, address normalization/decoding, EDC/DSM, SDP, misc, and perf counters.
- `mmPCTL*` at base `0x68e00`: power/deepsleep, register-save engine, and perf-counter definitions.
- `mmMMMC_VM_MX_L1_*`, `mmMM_ATC_L2_*`, `mmMMVM_*`, `mmMMMC_*`, `mmMMUTCL2_*` groups: L1 TLB status/perf, ATC L2 control, VM L2 control/fault handling/invalidation, per-context page-table programming, virtualization/shared-function registers, ATS/IOMMU control, and additional perf counters.

Dependencies and integration role: this header depends only on the preprocessor and include guards. Its real dependency is semantic: other AMDGPU/MMHUB source files must pair these offsets with companion bitfield/mask headers and the correct MMIO access helpers. It is an interface layer between software and fixed hardware register layout; naming shows it supports memory hub bring-up, VM fault/invalidation control, address translation, power management, arbitration, and telemetry.

Risks: correctness is entirely in the numeric constants. Any mismatch between ASIC generation and included offset header would silently target the wrong registers. The huge volume of repetitive macros makes manual auditing difficult, and the many reserved holes (`mmDAGB0_RESERVE*`) mean consumers must not infer contiguous functional register ranges from numbering alone. `BASE_IDX` is uniformly `0` here, so code that assumes multiple index banks from these macros would be wrong.

Study notes: read this as a hardware map, not code. The most useful entry points are the grouped prefixes:
- `DAGB0` for front-end request/credit flow control.
- `MMEA0` for DRAM/IO arbitration and address decode setup.
- `PCTL` for power-gating and register-save support.
- `MMVM_*` for GPU VM contexts, invalidation engines, page-table bounds, and protection fault reporting.
- `MMMC_*`/`MMUTCL2_*` for shared VM/IOMMU/ATS and perf infrastructure.
The `base address` comments plus per-register offsets indicate these constants are relative within each MMHUB block, likely consumed by higher-level register access macros elsewhere.
