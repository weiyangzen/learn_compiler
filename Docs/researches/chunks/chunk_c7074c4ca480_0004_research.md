# Chunk Research: chunk_c7074c4ca480_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h`
Line range: 21034-22477

## Scope

This chunk is the final slice of a generated-style AMD SoC21 enum header. It contains C enum constants, one preprocessor constant, section comments, and the closing header guard. There are no functions, structs, global variables, executable statements, or inline helper APIs in this range.

The range starts in the middle of `PH_PERFCNT_SEL`, at `PH_PERF_SEL_SC5_PA3_NULL_WE`, and continues through the end of that enum. It then defines several complete enum blocks for PH, RMI, PMM/GCR, UTCL1, IH, SEM, LSDMA, SMUIO ROM signature, and UVD EFC surface pixel formats before closing `_soc21_ENUM_HEADER`.

## APIs And Data Defined

The public interface exposed by this chunk is a set of C symbols used as numeric register field values or hardware selector values:

- `PH_PERFCNT_SEL` tail: performance counter selector values for PH scan converters `SC5`, `SC6`, and `SC7`, including PA FIFO reads/writes/full/empty/status, arbiter stall/starvation/busy events, sync windows, credit counters, pipe-transition events, per-SC arbitration rollups, and FIFO status selectors. The enum closes at line 21394.
- `PhSPIstatusMode`: three mode values for PH SPI status reporting: largest PA/PH FIFO count, arbiter-selected PA/PH FIFO count, and disabled.
- `RMIPerfSel`: two RMI performance selectors for all-CID write and read requests.
- `GCRPerfSel`: PMM/GCR selector values for request classes from SDMA0, SDMA1, CPC, CPG, CPF, RLC, PM, and PIO, plus virtual/physical/all request selectors, TLB shootdown selectors, outstanding request clock selectors, and UTCL2 request/return/filter/credit events.
- `UTCL1PerfSel`: UTCL1 performance selectors for requests, hits, misses, miss-handler behavior, UTCL2 traffic and return faults, stalls, bypass requests, and invalidation classes.
- `IH_CLIENT_TYPE`: interrupt handler client type selector values for graphics VMID, multimedia VMID, multi-VMID, and reserved.
- `IH_INTERFACE_TYPE`: interrupt handler interface values for legacy and register-write interfaces.
- `IH_PERF_SEL`: interrupt handler performance selectors for cycle/idle/input/buffer states, ring buffer fullness/overflow/pointer events, MC write state, BIF line events, client interrupts, per-VF RB0/RB1/RB2 full/overflow/writeback/wrap/drain-drop/load-rptr events, and assorted error/drop events.
- `IH_RING_ID`: interrupt, request, translation, and reserved ring IDs.
- `IH_VF_RB_SELECT`: VF ring-buffer selection modes based on client function ID, IH function ID, PF, or reserved.
- `SEM_PERF_SEL`: semaphore performance selectors for cycle/idle, request signal and wait states from SDMA/UVD/VCE/ACP/ISP/VP8/CPG/CPC clients, CPC offline engine waits and poll waits, MC read/write traffic, ATC traffic, XNACK, and invalidations.
- `LSDMA_PERF_SEL`: local SDMA performance selectors for ring/IB command state, executor idle, SRBM register send, MC read/write traffic, semaphore and interrupt handshakes, copy engine state/stalls, context changes, doorbells, L1/ATCL2/MMHUB traffic, invalidation/XNACK events, command-operation markers, CE/F32 trigger ranges, DRAM ECC, and NACK generation errors.
- `ROM_SIGNATURE`: a constant value `0x0000aa55` for the SMUIO ROM signature.
- `EFC_SURFACE_PIXEL_FORMAT`: UVD EFC surface pixel format values covering RGB/RGBA/ARGB/YCrCb variants, 10-bit and 12-bit MSB/LSB encodings, float/unorm/snorm 16-bit formats, planar 4:2:0 formats, packed 4:2:2 formats, fixed/float 11-11-10 or 10-11-11 formats, and mono formats.

These names are compile-time C enum constants or macros. Their numeric values are the ABI-like contract with hardware register fields and any driver code that programs or decodes those fields.

## Control Flow

There is no runtime control flow in this chunk. The file content is declarative: enum declarations, comments, one `#define`, and a final `#endif`.

The implied control flow is external. Driver code includes this header, selects one of these constants, writes that selector into a performance counter/control register, or decodes a register field against one of these enum values. For example, an IH perf counter configuration path may choose an `IH_PERF_SEL_*` value, while an EFC/UVD path may interpret a surface format using `EFC_SURFACE_PIXEL_FORMAT`.

## State And Data Effects

This chunk does not allocate storage or mutate state. It defines symbolic constants for hardware-visible state and counter selection domains:

- PH symbols describe scan-converter/PA FIFO and arbiter events, including state such as FIFO fullness, EOP handling, credits, starvation, and per-SC status.
- GCR and UTCL1 symbols describe GPU memory translation/cache request state, TLB invalidation classes, outstanding requests, miss-handler behavior, and UTCL2 responses.
- IH symbols describe interrupt ring state, virtual-function ring events, client interrupts, pointer wrap/load events, dropped interrupts, overflow, and writeback activity.
- SEM and LSDMA symbols describe synchronization, DMA, copy-engine, MMHUB, ATCL2/L1, memory-controller, interrupt, and invalidation traffic.
- `EFC_SURFACE_PIXEL_FORMAT` values describe image/surface layout state consumed by video/EFC hardware.

Correctness of the numeric values is significant because consumers often pass these values directly to MMIO register fields. A wrong value can select the wrong hardware event or pixel format without a C type error.

## Dependencies

This header slice depends on surrounding declarations in the same generated header for syntactic and semantic context:

- `PH_PERFCNT_SEL` begins before line 21034, so this chunk only contains the tail of that enum.
- The include guard `_soc21_ENUM_HEADER` begins earlier and is closed at line 22477.
- These enum values are meaningful only with companion SoC21 register headers and driver code that knows which register fields consume each enum domain.
- Hardware naming dependencies include PH/PA/SC, SPI status, RMI, PMM/GCR, UTCL1/UTCL2, IH, SEM, LSDMA, SMUIO ROM, and UVD EFC blocks.
- There are no local `#include` directives, conditional compilation branches, macro-generated enum bodies, or calls to helper macros in the visible range.

The code also depends on the C rule that enum constants are integer constants and on consumers using the matching enum namespace for the target register field. C does not enforce that an `IH_PERF_SEL` value is only used in an IH register field.

## Risks And Invariants

- The chunk starts mid-enum. A reader must combine it with the previous chunk to understand the full `PH_PERFCNT_SEL` domain and its opening typedef.
- Numeric continuity is a core invariant for most performance selector enums. `PH_PERFCNT_SEL` continues to `0x000003ff`; `IH_PERF_SEL` reaches `0x00000192`; `SEM_PERF_SEL` reaches `0x000000b4`; `LSDMA_PERF_SEL` reaches `0x0000007b`. Manual insertion or renumbering would change the hardware contract.
- Some enums intentionally contain numeric gaps. Examples visible here include `LSDMA_PERF_SEL` skipping from `0x15` to `0x18`, from `0x23` to `0x25`, and later gaps before CE FIFO/info selectors; `EFC_SURFACE_PIXEL_FORMAT` also has gaps between format families. Consumers should not assume dense ranges.
- Names are highly repetitive across SC, PA, RB, VF, engine, and format families. Copy/paste mistakes can compile cleanly while mapping a selector to the wrong unit or event.
- Several enum domains reuse the same numeric values from zero upward. Type names and target registers, not raw values, distinguish them.
- The final `#endif` means accidental edits near the end of this chunk can break inclusion of the entire generated header.
- `ROM_SIGNATURE` is a macro rather than an enum value, so it participates in preprocessor substitution and can collide if another included header defines the same macro name.

## Unresolved Cross-Chunk References

- The beginning of `PH_PERFCNT_SEL`, including its typedef line and earlier selector families through `SC5_PA3_FIFO_FULL`, is before this chunk.
- The surrounding header guard opening and any top-level includes/comments are outside this range.
- Actual register addresses, field masks, and access helpers that consume these enum values are in other generated headers or driver source files.
- Hardware behavior for each selector, including counter width, reset behavior, privilege/virtualization constraints, and programming order, is not visible in this enum-only slice.
- Consumers that map `EFC_SURFACE_PIXEL_FORMAT` to DRM/V4L2/video formats are outside this chunk.
- No following source chunk is required for this file after line 22477 because this range ends at the header guard close.
