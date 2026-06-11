# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_sdma_pkt_open.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_sdma_pkt_open.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_sdma_pkt_open.h/chunk-a55402b0f1db-00001-of-00002_research.md` |
| 2 | 262144-282244 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_sdma_pkt_open.h/chunk-a55402b0f1db-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a55402b0f1db-00001-of-00002`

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

### Chunk 2: `chunk-a55402b0f1db-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_sdma_pkt_open.h` (chunk)

- **Purpose:** This chunk is a generated-style register/packet layout header for Navi10 SDMA AQL packets. It encodes packet words and bitfields as preprocessor macros for two packet types visible here: `SDMA_AQL_PKT_COPY_LINEAR` and `SDMA_AQL_PKT_BARRIER_OR`.

- **Important symbols/configuration:**
  - Header bitfield packers follow a consistent pattern: `..._mask`, `..._shift`, and `...(x)` macros that mask then left-shift user values.
  - `SDMA_AQL_PKT_COPY_LINEAR_*` defines a 16-DW packet with:
    - header fields: `FORMAT`, `BARRIER`, `ACQUIRE_FENCE_SCOPE`, `RELEASE_FENCE_SCOPE`, `RESERVED`, `OP`, `SUBOP`
    - payload fields: `RETURN_ADDR_{LO,HI}`, `COUNT`, `PARAMETER_DST_SW`, `PARAMETER_SRC_SW`, `SRC_ADDR_{LO,HI}`, `DST_ADDR_{LO,HI}`, `COMPLETION_SIGNAL_{LO,HI}`
    - explicit reserved words `RESERVED_DW1`, `RESERVED_DW10`..`RESERVED_DW13`
  - `SDMA_AQL_PKT_BARRIER_OR_*` defines another 16-DW packet with:
    - same header field structure
    - five dependent addresses: `DEPENDENT_ADDR_0` through `DEPENDENT_ADDR_4`, each split into `LO` and `HI`
    - `COMPLETION_SIGNAL_{LO,HI}` and reserved words
  - Offsets are per DWORD index, so the macros describe exact binary layout, not C structs.

- **Dependencies:** This chunk is self-contained at the preprocessor level. Its practical dependency is on packet-construction code elsewhere that assembles SDMA command streams using these macros and writes the resulting DWORDs into GPU rings or queues.

- **Integration role:** This header is ABI/binary-tooling relevant. It is part of the boundary between driver software and SDMA hardware/firmware packet formats. Callers must combine these macros correctly to produce exact command encodings for linear copies, barrier dependencies, and completion signaling.

- **Risks:**
  - Heavy macro use means no type checking; invalid values are silently truncated by masks.
  - Reserved fields/words are exposed as writable macros, so misuse can violate hardware expectations.
  - Address fields are manually split into low/high 32-bit halves; callers can easily introduce endianness or truncation bugs.
  - The visible chunk begins mid-token (`nce_scope_shift  11`), so this partial view should not be treated as sufficient to validate the full header.

- **Study notes:**
  - Read these macros as a packet schema: each `*_offset` is the DWORD position, and each field macro packs bits within that word.
  - `COPY_LINEAR` appears to model async copy plus optional return/completion signaling.
  - `BARRIER_OR` appears to wait on or combine multiple dependency addresses before signaling completion.
  - The uniform naming scheme strongly suggests auto-generated hardware-interface definitions; consistency matters more here than readability.
