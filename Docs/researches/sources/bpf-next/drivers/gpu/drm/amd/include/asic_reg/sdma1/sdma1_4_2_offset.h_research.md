# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_offset.h

Source group: `group-001533-74724be1fea2`
Grouped report: `Docs/researches/groups/group-001533-74724be1fea2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_offset.h`

Defines symbolic MMIO register offsets for the AMD `SDMA1` engine, ASIC version `4.2.0`. This is a pure data header: no code, only `#define` constants guarded by `_sdma1_4_2_0_OFFSET_HEADER`. The comment identifies register block `sdma1_sdma1dec` with base address `0x6180`; individual `mmSDMA1_*` values are block-relative offsets, each paired with a `*_BASE_IDX` macro, which is uniformly `0` in this file.

Important symbol groups:
- Global/microcode/VM/control registers at low offsets, e.g. `mmSDMA1_UCODE_ADDR/DATA`, `VM_*`, `CNTL`, `STATUS_REG`, `POWER_CNTL`, `CHICKEN_BITS`, `GB_ADDR_CONFIG`, `UTCL1_*`, `PERFMON_*`, `GPU_IOV_VIOLATION_LOG`.
- Queue/context register families with highly regular layouts:
  - `GFX_*` for the graphics queue.
  - `PAGE_*` for the page/memory-management queue.
  - `RLC0_*` through `RLC7_*` for additional ring/queue contexts.
- Each queue family exposes the expected ring/IB control surface: `RB_CNTL`, `RB_BASE/_HI`, `RB_RPTR/WPTR`, `RB_WPTR_POLL_*`, `IB_CNTL`, `IB_BASE_LO/HI`, `IB_SIZE`, `DOORBELL`, `STATUS`, `CSA_ADDR_*`, `PREEMPT`, `MIDCMD_DATA0..8`, `MIDCMD_CNTL`, etc.

Dependencies and integration role:
- Depends only on the preprocessor; it is intended to be included by low-level AMD GPU driver code that performs register programming and polling.
- This header provides the offset layer only; meaningful use requires companion bitfield/mask definitions and MMIO access helpers from elsewhere in the driver stack.
- The regular naming/layout strongly supports table-driven or macro-driven queue programming across queue types, while still binding to SDMA1-specific register addresses.

Risks:
- Any mismatch between these constants and actual hardware documentation would silently target the wrong registers; this kind of file is ABI/hardware-contract sensitive.
- The many repeated queue blocks make copy/paste generation errors plausible, especially around offset continuity across `RLC0..RLC7`.
- `*_BASE_IDX` being always `0` suggests callers must understand broader address-base selection elsewhere; misuse could happen if code assumes these macros encode per-instance routing.

Study notes:
- Read this as a register map, not logic. The key structure is the progression from global engine registers to per-queue blocks.
- The offset spacing is useful: queue families are laid out in repeated windows, which helps verify whether a specific register belongs to GFX, PAGE, or a given RLC queue.
- For reverse-engineering driver behavior, pair these names with the matching bitfield header and with call sites that read/write `mmSDMA1_*` symbols.
