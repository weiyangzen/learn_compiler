## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`

**Purpose:**  
This generated-style AMDGPU register offset header defines MMIO register offset macros for the GC 11.0.3 graphics IP block. The visible chunk is entirely preprocessor constants: no functions, structs, executable logic, or includes. It is guarded by `_gc_11_0_3_OFFSET_HEADER`.

**Important Symbols / Configuration:**  
The file maps hardware register names to numeric offsets plus matching `*_BASE_IDX` selectors. Visible register groups are organized by `addressBlock` comments and base addresses, including:

- `gc_sdma0_sdma0dec` and `gc_sdma0_sdma1dec`: SDMA engine register blocks with control, status, timestamp, queue, ring buffer, indirect buffer, doorbell, preemption, AQL, mid-command, UTCL1, atomic, error, and scratch registers.
- SDMA queue definitions are repeated for queues `0` through `7` per SDMA engine, with regular offset spacing.
- `gc_sdma0_sdma0hypdec` / `gc_sdma0_sdma1hypdec`: hypervisor/virtualization-related SDMA registers such as `UCODE_ADDR`, `UCODE_DATA`, `VM_CTX_*`, `ACTIVE_FCN_ID`, `VIRT_RESET_REQ`, and register type tables.
- SDMA performance blocks: `*_perfsdec` for performance counter configuration/select registers and `*_perfddec` for counter data/result registers.
- Graphics core blocks: `GRBM`, `CP`, `PA`, `SQ`, `SHS`, `TP`, `GDS`, and beginning of `RB` register definitions.

`*_BASE_IDX` values are visibly either `0` or `1`, likely selecting different register aperture/base tables in AMDGPU register access helpers.

**Dependencies:**  
This header has no direct C dependencies in the visible chunk. It is meant to be included by AMDGPU driver source or other generated headers that use `regFOO` constants with register read/write macros. Correct use depends on external code knowing how to combine offsets with `BASE_IDX`.

**Integration Role:**  
The file provides the authoritative symbolic names for GC 11.0.3 register access. Driver code can use macros such as `regSDMA0_CNTL`, `regGRBM_STATUS`, `regCP_STAT`, or `regSQ_CONFIG` instead of hard-coded offsets. It is ABI/binary-tooling relevant because these constants directly encode hardware register layout for this GPU IP version.

**Risks:**  
Incorrect offsets or `BASE_IDX` values would cause reads/writes to target the wrong hardware register, which can break GPU initialization, scheduling, reset, virtualization, performance counters, or debugging. The visible chunk is highly repetitive, so copy-generation errors are plausible if edited manually. The chunk ends mid-definition at `#define regDB_DEBUG5`, so this is only a partial view and cannot confirm file completeness or closing header guard.

**Study Notes:**  
Treat this as generated hardware metadata, not hand-authored logic. Useful patterns to recognize:

- SDMA0 register offsets start at `0x0000`; SDMA1 mirrors many names at `0x0600`.
- Per-queue SDMA register groups repeat with predictable fields: `RB_*`, `IB_*`, `DOORBELL*`, `CSA_ADDR_*`, `SCHEDULE_CNTL`, `PREEMPT`, `RB_AQL_CNTL`, and `MIDCMD_*`.
- Higher-level GC blocks begin after SDMA definitions, with `GRBM` around `0x0da0`, `CP` around `0x0e20`/`0x0f3c`, `PA` around `0x0fcd`, `SQ` around `0x10a0`, and shader/texture/GDS/RB blocks afterward.
- Register names encode subsystem purpose; bit meanings are not present here and would require corresponding mask/shift headers or hardware docs.
