## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated AMD GPU register bitfield header for GC 11.0.0. It defines `#define` constants for register field shifts and masks, not executable logic. The visible portion covers command processor, shader processor input, and HQD/MQD queue programming fields.

Important visible groups:

- `gc_cppdec`: command processor fields for CU mask addressing, ring buffers, interrupt enable/status, VMID reset/preempt/status, doorbells, UTCL1 fault controls, ECC/fatal error reporting, soft reset, DMA watchpoints, SDMA coordination, suspend/resume, DDID, and GFX HQD/MQD control.
- `gc_spipdec`: SPI arbitration, pipe percentage controls, per-VMID debug/trap controls, compute queue reset, and wavefront context save.
- `gc_cpphqddec`: compute HQD/MQD queue state, persistent state, queue priority/quantum, PQ base/read/write pointers, doorbell control, and PQ control fields. The chunk ends mid-definition at `CP_HQD_PQ_CONTROL_`.

Key symbols are consistently named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These are intended to be combined with register access helpers elsewhere, likely using companion address headers and AMDGPU macros. Examples of high-risk hardware-facing fields include `CP_RB*_CNTL`, `CP_INT_CNTL*`, `CP_HQD_*`, `CP_GFX_HQD_*`, `CP_RB_DOORBELL_CONTROL`, `CP_HQD_PQ_DOORBELL_CONTROL`, `CP_DMA_WATCH*`, `CP_VMID_RESET`, and `CP_SOFT_RESET_CNTL`.

Dependencies are purely preprocessor-level: this file depends on consumers knowing the matching register addresses and using the masks/shifts correctly. There are no includes, functions, structs, or runtime checks visible in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code uses these constants to encode/decode 32-bit MMIO register values for AMD GC 11.0.0 command queues, interrupts, memory fault reporting, scheduling, and queue doorbell behavior.

Risks and study notes:

- Many fields encode alignment by shifting low address bits away, for example address fields with shifts `0x2`, `0x3`, `0x6`, `0x7`, or `0xc`; misuse can silently program truncated or misaligned GPU addresses.
- Reserved fields are explicitly named in some registers. Consumers should avoid writing nonzero reserved bits unless existing driver code proves it is intentional.
- Ring/HQD fields are duplicated across `RB0`, `RB1`, generic `RB`, GFX HQD, and compute HQD variants; similar names do not guarantee identical masks.
- Interrupt enable and status masks mirror each other across global, ring, ME/pipe, and CPC registers, but available bits differ by ring/pipe.
- The `L` suffix makes constants long integers; consumers should still use fixed-width unsigned types when composing MMIO values to avoid signedness surprises around high-bit masks like `0x80000000L`.
- Because this is generated hardware metadata, manual edits are risky unless synchronized with the source register database.
