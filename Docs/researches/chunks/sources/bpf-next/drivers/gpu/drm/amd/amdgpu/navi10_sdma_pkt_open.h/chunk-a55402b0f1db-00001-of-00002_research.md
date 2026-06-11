## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_sdma_pkt_open.h` (partial chunk)

**Purpose**
This header is a low-level SDMA packet layout definition file for Navi10-class AMD GPUs. It exposes the hardware command ABI as preprocessor constants: opcode/sub-opcode IDs plus per-packet field encoders for individual DWORDs, bit masks, and shifts.

**Important symbols and configuration**
- Global op/sub-op IDs define the SDMA command space: `SDMA_OP_*`, `SDMA_SUBOP_*`, `HEADER_AGENT_DISPATCH`, `HEADER_BARRIER`, and GCR control helpers like `SDMA_GCR_*`.
- A common pattern repeats for each packet family:
  - `..._offset`: DWORD index within the packet.
  - `..._mask`: field width mask.
  - `..._shift`: bit position.
  - `...(x)`: encode helper for inserting a value.
- Visible packet families include:
  - Copy paths: linear, physical linear, dirty page, broadcast, subwindow, tiled, tiled-broadcast, tiled-to-tiled, tiled subwindow, struct copy.
  - Write/fill paths: untiled/tiled writes, constant fill, multi-fill, write-increment.
  - VM/page-table ops: `PTEPDE_COPY`, `PTEPDE_COPY_BACKWARDS`, `PTEPDE_RMW`, `VM_INVALIDATION`, `GPUVM_INV`.
  - Sync/control: indirect buffer execution, semaphore, fence, SRBM write, pre-exec, conditional exec, polling variants, atomics, timestamps, trap/dummy trap, GCR request, NOP.
  - AQL bridge begins near the end with `SDMA_AQL_PKT_HEADER_*` and `SDMA_AQL_PKT_COPY_LINEAR_*`, but the chunk is truncated mid-definition.
- Many packets expose cache/coherency/security knobs such as `tmz`, `encrypt`, `snoop`, `sys`, `gcc`, `gpa`, `l2_policy`, `swizzle_mode`, `pipe_config`, and `vmid`.

**Dependencies**
- No C includes or types are visible; this is a standalone macro header guarded by `__NAVI10_SDMA_PKT_OPEN_H_`.
- It depends implicitly on caller code to assemble packet DWORD arrays correctly and to know the semantic units of each field.
- Hardware/firmware coupling is strong: macro names and bit layouts are effectively part of the GPU command ABI.

**Integration role**
- This file is the encoding contract used by amdgpu SDMA ring-building code. Driver code elsewhere will combine these macros to emit exact packet words consumed by the SDMA engine.
- It also acts as documentation for packet formats across memory movement, cache invalidation, synchronization, and VM management paths.

**Risks**
- No type safety or bounds checking: any wrong value, wrong unit, or missing mask discipline will silently generate malformed packets.
- Similar packet families have subtly different bit widths and shifts; examples visible here include different `count`, `depth`, and address packing conventions between normal and BC variants.
- Field names are repetitive and machine-generated-looking, which reduces readability and makes copy/paste mistakes likely.
- Security/coherency bits (`tmz`, `encrypt`, `gpa`, `sys`, `snoop`, `l2_policy`) are easy to misconfigure and could cause invalid memory behavior or incorrect cache visibility.
- This chunk is incomplete, so conclusions about the AQL packet section must be limited.

**Study notes**
- Read this as a packet ABI table, not conventional logic.
- Start from top-level enums/macros: `SDMA_OP_*`, `SDMA_SUBOP_*`, `SDMA_GCR_*`.
- Then group packet formats by workflow:
  - data movement,
  - synchronization/control,
  - VM/page-table maintenance,
  - AQL interop.
- When tracing call sites, verify three things for each emitted packet:
  - packet DWORD count/order,
  - units and ranges for each encoded field,
  - whether the path uses standard or BC/tiled/subwindow variants.
