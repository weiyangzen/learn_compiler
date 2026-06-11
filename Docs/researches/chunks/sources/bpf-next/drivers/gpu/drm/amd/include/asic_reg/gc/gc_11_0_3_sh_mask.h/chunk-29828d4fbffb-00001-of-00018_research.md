## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This is a generated-style AMD GPU register bitfield header for the GC 11.0.3 SDMA0 block. It defines preprocessor constants for register field shifts and masks, not executable logic. The visible chunk is entirely C header macro data guarded by `_gc_11_0_3_SH_MASK_HEADER`.

Important symbols are the `SDMA0_*__*__SHIFT` and `SDMA0_*__*_MASK` macros. They describe bit positions and masks for SDMA0 control, status, queue, interrupt, memory translation, clock-gating, ECC/EDC, doorbell, AQL, preemption, watchdog, and queue context registers. Examples include `SDMA0_CNTL__TRAP_ENABLE_MASK`, `SDMA0_STATUS_REG__IDLE_MASK`, `SDMA0_UTCL1_PAGE__ADDR_IS_PA_MASK`, and repeated queue register groups such as `SDMA0_QUEUE0_RB_CNTL` through `SDMA0_QUEUE7_*`.

Dependencies are implicit: consumers need matching register address definitions elsewhere, plus helper macros/functions that combine masks and shifts when programming MMIO registers. This file itself includes no other headers and declares no types or functions.

Its integration role is ABI/binary-tooling relevant because these constants encode the hardware register layout expected by the AMD DRM driver. Any mismatch between masks/shifts and silicon documentation can cause incorrect MMIO programming, broken DMA queue setup, bad VM/TLB invalidation behavior, incorrect interrupt handling, or silent data corruption.

Risks are mostly maintenance and correctness risks: many repeated queue blocks are easy to update inconsistently; reserved fields are exposed as writable-looking masks; wide masks use `L` suffix, so call sites should avoid signed-width assumptions; address fields often require alignment shifts such as `0x2` or `0x5`; and the chunk ends mid-definition at `SDMA0_QUEUE7_RB_AQL_CNTL__AQL_PACKET_SIZE__SHIFT`, so this is only a partial view of the file.

Study notes: read this alongside the matching GC 11.0.3 register-offset header and SDMA driver implementation. Pay attention to common patterns: `_SHIFT` gives the low bit, `_MASK` gives the already-positioned field mask, queues 0-7 mostly mirror one another, and UTCL1/XNACK/IOV fields are especially relevant to GPUVM fault handling and virtualization.
