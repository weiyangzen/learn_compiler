## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

**Purpose:** Hardware register bitfield definition header for AMD GC 11.0.0 SDMA blocks. This chunk defines preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. It contains no functions, types, or runtime logic.

**Important symbols/configuration:** The visible portion starts with an include guard `_gc_11_0_0_SH_MASK_HEADER` and covers `addressBlock: gc_sdma0_sdma0dec`, then begins `gc_sdma0_sdma1dec`. Most content is for `SDMA0_*` registers: global control/status, timestamps, power, watchdog, ECC/EDC, clock gating, UTCL1 translation/invalidation/XNACK status, queue reset/status, and queue-specific programming for queues `0` through `7`.

Key repeated queue fields include `*_RB_CNTL`, `*_RB_BASE(_HI)`, `*_RB_RPTR/WPTR(_HI)`, `*_IB_CNTL`, `*_IB_BASE_*`, `*_DOORBELL*`, `*_SCHEDULE_CNTL`, `*_RB_AQL_CNTL`, `*_PREEMPT`, and `*_MIDCMD_*`. These encode ring buffer enable/size, polling/writeback behavior, VMID, indirect buffer state, doorbell enable/capture/offset, AQL mode, preemption, and saved mid-command data.

**Dependencies:** This header has no visible `#include`s and depends only on the C preprocessor. The macros are raw constants with hexadecimal masks, usually 32-bit register masks with an `L` suffix.

**Integration role:** The visible role is to provide bit positions and masks for low-level AMD DRM GPU register programming. Code that reads or writes GC 11.0.0 SDMA MMIO/register values would combine these masks and shifts with register addresses defined elsewhere. The file is ABI/binary-tooling relevant because these constants describe hardware-visible bit layouts.

**Risks:** This is mechanically repetitive and likely generated; hand edits are risky. A wrong shift or mask would silently program the wrong hardware bits. Reserved masks such as `SDMA0_CHICKEN_BITS__RESERVED_MASK`, `SDMA0_QUEUE_RESET_REQ__RESERVED_MASK`, and queue/control reserved fields should not be treated as usable feature bits. The chunk is partial: it ends while beginning `SDMA1_CNTL`, so SDMA1 coverage is incomplete here.

**Study notes:** Read the file by register family, not linearly. The most useful structure is: global SDMA engine controls first, memory translation/UTCL1 next, then per-queue register blocks. Queue blocks are nearly identical, so queue `0` can be studied as the template before comparing queues `1`-`7` for small field differences.
