## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

Partial generated-style C header defining bitfield `__SHIFT` and `__MASK` macros for AMD GC 11.0.0 SDMA hardware registers. This chunk is mostly SDMA1 register fields, then begins SDMA0/SDMA1 hyp-dec ucode fields near the end. It contains no functions, types, includes, or executable logic.

Purpose: provide the hardware register bit layout used by AMDGPU driver code to encode/decode SDMA control, status, queue, VM, interrupt, ECC/EDC, microcode, and doorbell registers. These macros are ABI-relevant because they describe the binary register interface between kernel driver code and GPU hardware.

Important visible symbol groups:

- `SDMA1_CNTL`, `SDMA1_CNTL1`: global SDMA1 control bits for traps, swap behavior, preemption, page fault/null/retry interrupts, performance counters, and idle/preempt interrupts.
- `SDMA1_STATUS*_REG`: status snapshots for SDMA engine state, queues, command execution, outstanding requests, clock-gating, XNACK fault flags, active queue IDs, and idle/stall indicators.
- `SDMA1_CHICKEN_BITS`, `SDMA1_CHICKEN_BITS_2`: tuning/workaround-style fields for burst behavior, combining, copy overlap, RAW checks, clock-gating overrides, FIFO watermarks, and polling behavior.
- `SDMA1_GB_ADDR_CONFIG`, `SDMA1_TILING_CONFIG`: graphics/memory addressing layout fields such as pipe count, interleave size, compressed fragments, shader engines, RBs, and PKRs.
- `SDMA1_UTCL1_*`: VM/TLB-facing control and diagnostics, including page behavior, invalidation, FIFO watermarks, read/write status, XNACK fault address/vector/flag reporting, and invalidation descriptors.
- `SDMA1_QUEUE_STATUS0`, `SDMA1_QUEUE_RESET_REQ`, `SDMA1_QUEUE{0..7}_*`: per-queue ring buffer, indirect buffer, context status, doorbell, schedule, preempt, AQL, write-pointer polling, CSA, and mid-command state fields.
- `SDMA1_EDC_*`, `SDMA1_FED_STATUS`: error-detection/correction configuration, counters, clear controls, and fetch/data ECC status bits.
- `SDMA1_UCODE_CHECKSUM`, `SDMA1_UCODE1_CHECKSUM`, `SDMA0_UCODE_*`, `SDMA1_UCODE_*`: microcode address/data/checksum fields; the chunk ends mid-definition at `SDMA1_UCODE_DATA__VALUE__SHIFT`.

Dependencies and integration role: the visible code depends only on the C preprocessor. In normal use, driver code combines these masks and shifts with register address definitions from companion ASIC register headers to read, write, set, clear, or extract individual hardware fields. The repeated queue macros suggest consumers can either address queues explicitly or generate per-queue logic elsewhere, but this file itself provides only constants.

Risks: incorrect mask/shift values would directly corrupt hardware programming. Several fields are reserved, so callers must avoid writing arbitrary values through broad masks like `RESERVED_MASK`. Many address fields have alignment encoded in the shift/mask, for example low-address fields shifted by `0x2` or `0x5`; ignoring that can produce misaligned ring/IB/doorbell/CSA addresses. Queue blocks are highly repetitive, making copy/paste drift hard to spot. The chunk is partial, starting after an earlier SDMA1 field and ending before completing `SDMA1_UCODE_DATA`, so boundary context and header guards are not visible.

Study notes: read each macro pair as `field_value = (reg & MASK) >> SHIFT`, and write as `(value << SHIFT) & MASK`. Queue registers 0 through 7 share nearly identical layouts for RB, IB, context, doorbell, AQL, preempt, and mid-command data. VM/XNACK fields are central for page fault diagnostics. AQL and mid-command preemption fields indicate interaction with command scheduling and context switching.
