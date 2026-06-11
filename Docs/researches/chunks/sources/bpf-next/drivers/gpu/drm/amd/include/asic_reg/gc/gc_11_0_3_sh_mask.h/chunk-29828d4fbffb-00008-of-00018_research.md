## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for the GC 11.0.3 graphics IP. It defines `#define` constants for register field shifts and masks, mostly for command processor, graphics/compute queue management, interrupts, doorbells, context save/suspend, debug, ECC/EDC, UTCL1 fault status, DMA watchpoints, and SPI arbitration/debug controls.

Important symbol patterns:

- Every visible symbol follows `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Values are 32-bit register bit positions and masks, usually suffixed with `L`.
- Many register groups are duplicated by instance or role:
  - Ring buffer controls: `CP_RB_CNTL`, `CP_RB0_CNTL`, `CP_RB1_CNTL`, `CP_GFX_HQD_CNTL`, `CP_HQD_PQ_CONTROL`.
  - Read/write pointer and base address fields: `*_BASE`, `*_BASE_HI`, `*_RPTR`, `*_WPTR`, `*_ADDR`, `*_ADDR_HI`.
  - Interrupt enable/status pairs: `CP_INT_CNTL`, `CP_INT_STATUS`, `*_RING0`, `*_RING1`, `CP_ME{1,2}_PIPE{0..3}_INT_{CNTL,STATUS}`, `CPC_INT_{CNTL,STATUS}`.
  - Compute engine fault/error signals: `CP_MEC{1,2}_F32_INTERRUPT`, `CP_MEC{1,2}_F32_INT_DIS`.
  - HQD/MQD queue registers: `CP_GFX_HQD_*`, `CP_HQD_*`, `CP_MQD_*`, `CP_GFX_MQD_*`.

Key functional areas visible:

- **Ring buffers and queues:** `RB_BUFSZ`, `RB_BLKSZ`, `RB_RPTR`, `RB_WPTR`, `RB_BASE`, `RB_EXE`, `KMD_QUEUE`, and `DOORBELL_*` fields describe command queue/ring setup and host notification paths.
- **Doorbell handling:** `CP_RB_DOORBELL_CONTROL`, `CP_HQD_PQ_DOORBELL_CONTROL`, `CP_RB_DOORBELL_RANGE_*`, and `CP_RB_DOORBELL_CLEAR` encode doorbell offsets, enable/hit bits, source selection, and range limits.
- **Interrupt routing/status:** interrupt fields cover ECC, GPF, WRM timeout, privileged register/instruction violations, opcode/reserved-bit errors, timestamps, dequeue requests, suspend/resume, and generic interrupt slots.
- **Preemption/suspend/context save:** `CP_VMID_PREEMPT`, `CP_VMID_STATUS`, `CP_SUSPEND_*`, `CPC_SUSPEND_*`, and `CP_GFX_HPD_*` expose fields for VMID preemption, suspend/resume requests, context-save memory layout, and queue state.
- **Debug and reset:** `CP_DEBUG`, `CP_CPF_DEBUG`, `CP_CPC_DEBUG`, `CP_SOFT_RESET_CNTL`, and related busy hysteresis registers provide low-level control over debug bus behavior, clock gating overrides, pipeline reset behavior, and busy thresholds.
- **ECC/EDC/fault reporting:** `CP_ECC_FIRSTOCCURRENCE`, `GB_EDC_MODE`, `CC_GC_EDC_CONFIG`, `*_UTCL1_STATUS`, and `*_UTCL1_ERROR` define error capture and fault status fields.
- **SPI block transition:** the chunk enters `addressBlock: gc_spipdec`, defining SPI arbitration and per-VMID debug/trap controls, then `addressBlock: gc_cpphqddec`, defining CP HQD/HQD queue descriptor controls.

Dependencies are implicit: this header contains only preprocessor constants and depends on consumers to combine masks/shifts correctly when programming MMIO registers. It likely pairs with address-definition headers for register offsets, but those are not visible in this chunk. There are no functions, structs, includes, or runtime code in the visible content.

Integration role: this file is ABI/binary-tooling-relevant because these constants define the bit layout used by the AMD DRM driver when programming GC 11.0.3 hardware registers. Incorrect values would directly affect GPU queue setup, interrupt handling, reset paths, fault reporting, and context management.

Risks and caveats:

- The chunk starts mid-file and ends mid-definition at `CP_HQD_DEQUEUE_REQUEST__DEQUEUE_REQ__SHIFT`, so surrounding include guards, generation metadata, earlier register blocks, and later fields are unavailable.
- These constants are hardware-contract data; manual edits are high risk unless regenerated from the authoritative register specification.
- Many fields have similar names across GFX, MEC, CPC, CPF, CPG, ring, and HQD contexts. Using the wrong instance-specific macro can silently program the wrong bit layout.
- Address fields often start at aligned shifts such as `0x2`, `0x3`, `0x6`, `0x7`, or `0xc`; callers must pass already-compatible addresses and preserve required alignment.
- Reserved fields are explicitly named in several registers, so consumers should avoid writing arbitrary values outside documented masks.

Study notes:

- Read this as a register schema, not normal C logic.
- Pair each `*_MASK` with its matching `*_SHIFT`; masks encode field width and position.
- Watch repeated control layouts: `RB_BUFSZ/TMZ/RB_BLKSZ/MIN_AVAILSZ/CACHE_POLICY/RB_EXE/KMD_QUEUE` appears across multiple queue/ring control registers.
- Interrupt enable and status registers intentionally mirror many bit positions, which helps map enable bits to observed fault/status bits.
- The `addressBlock` comments mark hardware sub-block boundaries and are useful landmarks when correlating with generated register address headers or driver code.
