## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma1_qm_regs.h`
- Purpose: auto-generated MMIO register map for Gaudi `DMA1_QM` (`QMAN`) at base `0x528000`; this is a hardware-address catalogue, not executable logic.
- Important symbols/configuration: macros are grouped by subsystem: `GLBL_*` for queue-manager global config/status/security, `PQ_*` for four producer queues, `CQ_*` for five completion queues, `CP_*` for command-processor message/fence/barrier state, `ARB_*` for arbitration/credit scheduling, plus `CGM_*`, local-range, indirect APB gateway, and global error registers.
- Dependencies: pure preprocessor header with only a guard; real users must come from driver code that performs MMIO reads/writes and separately knows field encodings and programming order.
- Integration role: defines the ABI-like contract between Gaudi queue-manager driver code and DMA1 queue-manager hardware; offsets here must line up exactly with silicon/firmware expectations.
- Risks: this file is explicitly auto-generated, so hand edits would be overwritten; the large repeated register families make copy/paste or wrong-index usage easy; confusing `DMA1_QM` addresses with another engine’s `QM` header would silently target the wrong MMIO window.
- Study notes: treat it as a layout map. The most useful mental model is `GLBL -> PQ -> CQ -> CP -> ARB -> misc/error`, with indexed queue resources showing the hardware fan-out.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma2_core_regs.h`
- Purpose: auto-generated register definitions for the `DMA2_CORE` engine at base `0x540000`; this block looks like the actual DMA execution unit rather than its queue manager.
- Important symbols/configuration: `CFG_0/1`, `LBW_MAX_OUTSTAND`, source/destination base address registers, multi-dimensional transfer sizing via `SRC_TSIZE_*`, `SRC_STRIDE_*`, `DST_TSIZE_*`, `DST_STRIDE_*`, launch via `COMMIT`, completion writeback via `WR_COMP_*`, protection/security via `PROT`, `SECURE_PROPS`, `NON_SECURE_PROPS`, read/write QoS and inflight throttles, rate limiters, error reporting, status, and debug-memory/debug-counter registers.
- Dependencies: no code-level dependencies besides the C preprocessor; consumers need matching bitfield definitions elsewhere and low-level MMIO helpers.
- Integration role: this header anchors descriptor programming for DMA2 data movement, including tensor/strided transfers and completion signaling.
- Risks: base/stride/size registers strongly imply order-sensitive programming; writing the wrong engine’s header would redirect traffic to another DMA core; no semantic guards exist in the header itself.
- Study notes: the register ordering suggests a setup flow of config -> src/dst geometry -> completion target -> security/QoS -> `COMMIT` -> inspect `STS*`/error/debug.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma2_qm_regs.h`
- Purpose: auto-generated MMIO map for `DMA2_QM` (`QMAN`) at base `0x548000`.
- Important symbols/configuration: same queue-manager structure as DMA1: global config/security/status, four producer queues (`PQ_*`), five completion queues (`CQ_*`), command-processor registers (`CP_*`) for message bases, fences, current instruction and barriers, then arbitration (`ARB_*`) and fabric/range/error support registers.
- Dependencies: standalone macro header; meaningful use depends on external code that understands register fields, queue formats, and MMIO access sequencing.
- Integration role: supplies the fixed register offsets for the DMA2 submission/completion/arbitration path, likely paired with the separate `DMA2_CORE` engine definitions.
- Risks: the file is nearly isomorphic to other `*_qm_regs.h` variants except for address base, so wrong-header inclusion is a realistic maintenance hazard; the repeated indexed resources can also hide off-by-one queue selection mistakes.
- Study notes: compare against other `DMAx_QM` headers by base address only; structurally this is the same hardware template reused per DMA instance.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma3_core_regs.h`
- Purpose: register map for `DMA3_CORE` at base `0x560000`, again representing a DMA execution block.
- Important symbols/configuration: identical register families to `DMA2_CORE`: config, LBW outstanding limit, source/destination base pointers, multidimensional transfer sizes/strides, `COMMIT`, write-completion address/data, security/protection knobs, outstanding/inflight/QoS controls, rate limiting, error capture, status, and debug counters/state.
- Dependencies: header-only constant definitions; relies on other code for register field semantics and actual MMIO operations.
- Integration role: provides the per-engine address constants required to program DMA3 transfers and inspect its state/errors.
- Risks: the strong similarity across DMA cores means address-family mixups are the primary hazard; because nothing here encodes types or ranges, misuse is compile-time invisible.
- Study notes: once one `DMA*_CORE` header is understood, the rest are mostly base-address substitutions; focus on the transfer geometry and completion/error registers.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma3_qm_regs.h`
- Purpose: queue-manager register definitions for `DMA3_QM` at base `0x568000`.
- Important symbols/configuration: same `QMAN` template: `GLBL_*`, indexed `PQ_*` and `CQ_*`, `CP_*` for command processing/fences/barriers, `ARB_*` for credits/weights/quiet period/message routing, then `CGM_*`, local range, APB gateway, and global error/mem-init status.
- Dependencies: only include guard and macro definitions; requires external field definitions and queue-management code.
- Integration role: fixes the DMA3 queue-manager hardware ABI, likely used by driver paths that enqueue work and drain completion/fence state for DMA3.
- Risks: repeated macro families are easy to misuse programmatically if code constructs indices manually; auto-generated nature means local fixes should happen in the generator, not here.
- Study notes: the presence of 4 producer queues, 5 completion queues, and 32 arb master credit/status slots is worth retaining when reasoning about fan-out and scheduling capacity.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma4_core_regs.h`
- Purpose: auto-generated register offset header for `DMA4_CORE` at base `0x580000`.
- Important symbols/configuration: same core-DMA set: engine config, src/dst base addresses, tensor extents and strides, `COMMIT`, completion writeback, transaction protection/security attributes, read/write outstanding-depth and cache/user controls, rate limiting, error reporting, status, and debug memory/counters.
- Dependencies: pure macro header; consumers need separate code for bitfield composition and MMIO.
- Integration role: maps the DMA4 execution engine’s control/status interface into compile-time constants for the Gaudi driver.
- Risks: ABI fragility is the main concern; any stale generator output or accidental mix with another core header would misprogram hardware without help from the type system.
- Study notes: this header is structurally interchangeable with the other `DMA*_CORE` files; track it mainly by base address and engine number.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma4_qm_regs.h`
- Purpose: auto-generated queue-manager register map for `DMA4_QM` at base `0x588000`.
- Important symbols/configuration: global queue-manager controls, four PQ register banks, five CQ register banks, command-processor message/fence/barrier/debug blocks, arbitration weights/credits/status, and supporting CGM/range/APB/error registers.
- Dependencies: no direct code dependencies beyond inclusion; operational meaning lives in surrounding driver logic and hardware spec.
- Integration role: used wherever driver code needs hardcoded offsets for DMA4 queue setup, completion handling, fence management, or arbitration tuning.
- Risks: duplicated structure across all `QM` headers increases the chance of selecting the wrong header in shared code paths; indexed resources also require careful queue-number matching with software data structures.
- Study notes: if reviewing queue logic, this header is best read by subsystem rather than linearly; the late `ARB_*` cluster is the scheduler-facing part of the block.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma5_core_regs.h`
- Purpose: register definitions for `DMA5_CORE` at base `0x5A0000`.
- Important symbols/configuration: the visible interface matches other DMA core blocks: config, source/destination addressing, multidimensional geometry, launch and completion signaling, security and AXI transaction controls, rate limiting, error latching, status, and debug/inspection registers.
- Dependencies: header-only constants, meant to be consumed by low-level Gaudi DMA driver code.
- Integration role: forms the address contract for programming DMA5 transfers and diagnosing engine behavior.
- Risks: there is no contextual metadata beyond macro names, so consumers must avoid assuming semantic differences from other cores unless enforced elsewhere; wrong engine targeting remains the central failure mode.
- Study notes: the consistent register naming across cores suggests shared driver routines parameterized by engine-specific header constants or base addresses.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma5_qm_regs.h`
- Purpose: queue-manager register offsets for `DMA5_QM` at base `0x5A8000`.
- Important symbols/configuration: same QMAN layout as earlier instances: `GLBL_*`, `PQ_*`, `CQ_*`, `CP_*`, `ARB_*`, `CGM_*`, range/APB gateway, and global error/memory-init state.
- Dependencies: none beyond preprocessing; all higher-level semantics are external.
- Integration role: exposes DMA5 submission/completion/control-plane register addresses to the driver, complementing the separate DMA5 core execution block.
- Risks: because these headers are generated and largely identical except base address, diff review can miss incorrect regenerations or mismatched include usage; the macros themselves provide no bounds checking on queue indices.
- Study notes: `CP_MSG_BASE*`, `CP_FENCE*`, and `CQ_*` are the most likely touchpoints for software-visible synchronization and completion paths.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma6_core_regs.h`
- Purpose: auto-generated MMIO definitions for `DMA6_CORE` at base `0x5C0000`.
- Important symbols/configuration: includes engine config, outstanding-depth caps, src/dst base addresses, multidimensional sizes and strides, commit/completion registers, protection and security properties, read/write QoS settings, rate limit config, error capture, status, and debug state.
- Dependencies: macro-only header; functional use depends on separate low-level driver code and hardware bit definitions.
- Integration role: compile-time source of register offsets for DMA6 programming and telemetry.
- Risks: the headers encode only offsets, not meaning or valid value ranges; integration bugs will show up only at runtime against hardware. Wrong-instance use is especially plausible in shared helper code.
- Study notes: keep the distinction clear between `*_CORE` headers for transfer execution and `*_QM` headers for queueing/scheduling around that execution engine.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma6_qm_regs.h`
- Purpose: queue-manager register map for `DMA6_QM` at base `0x5C8000`.
- Important symbols/configuration: same reusable `QMAN` macro taxonomy: global block, PQ/CQ banks, command processor message/fence/barrier state, arbitration credits/weights/status, and support/error blocks.
- Dependencies: no code constructs beyond macros and include guard; field packing and access methods are external.
- Integration role: hardcodes the MMIO layout for DMA6 queue submission, completion tracking, synchronization fences, and arbitration controls.
- Risks: structural repetition makes automated code generation quality critical; if the generator or include selection is wrong, the compiler will not help. `IND_GW_APB_*` also suggests indirect sideband access that could be particularly dangerous if misaddressed.
- Study notes: this header is best understood as a mirror of the queue-manager hardware partition, with address ranges clustered by function rather than randomly assigned.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma7_core_regs.h`
- Purpose: auto-generated register offsets for `DMA7_CORE` at base `0x5E0000`; this is the last DMA core header visible in the prompt.
- Important symbols/configuration: same execution-engine pattern as DMA2-DMA6: config, base pointers, transfer extents/strides, `COMMIT`, completion writeback, protection/security, read/write outstanding and cache/user control, rate limiting, error registers, status, and debug counters/memory.
- Dependencies: preprocessor-only constants; no local types, enums, or inline helpers.
- Integration role: final per-engine mapping needed to drive DMA7 data movement and read back fault/debug state.
- Risks: since `dma7_qm_regs.h` is not present in the prompt, avoid assuming queue-manager coverage from this subset alone; within this file, the main hazard remains silent misuse of engine-specific offsets.
- Study notes: as with the other core headers, the real value is in recognizing the programming sequence implied by the register order and the one-to-one reuse of the `DMA_CORE` prototype across engine instances.
