## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme2_ctrl_regs.h`
- Auto-generated MMIO address map for Gaudi `MME2_CTRL`; it exposes the hardware-programmable descriptor surface for one MME block and should be treated as hardware ABI, not hand-maintained source.
- The `ARCH_*` register group holds the live descriptor: split 64-bit base addresses for tensor roles `S/L/O`, convolution and loop parameters, per-tensor `VALID_ELEMENTS`, `LOOP_STRIDE`, `ROI_SIZE`, `SPATIAL_STRIDES`, AGU ROI/start offsets, sync-object/perf/padding/meta-data fields, and descriptor-side rate-limiter/PCU knobs.
- Control/status registers at `CMD`, `STATUS1`, `RESET`, `QM_STALL`, `INTR_*`, `LOG_SHADOW`, `PCU_RL_*`, `PROT`, and debug counters show that this block is both programmable and observable at runtime, not just a passive descriptor RAM.
- Four `SHADOW_{0..3}_*` banks duplicate the descriptor layout, likely for queued/captured descriptor state; integration code can reuse the same field ordering when targeting live vs shadow windows, but must substitute the correct base addresses.
- Risks and study notes: many fields encode `*_MINUS_1`, high/low address halves, and repeated `LOCAL`/`REMOTE` AGU variants, so off-by-one and wrong-window bugs are easy; there are no bit masks here, so field packing logic must come from companion headers or handwritten shifts elsewhere.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme2_qm_regs.h`
- Auto-generated register map for the `MME2_QM` queue manager (`Prototype: QMAN`), covering submission queues, completion queues, control-processor state, arbitration, clock gating, QoS/rate limiting, indirect APB access, and global error capture.
- Important groups are `GLBL_*` for enable/protection/error/security state, `PQ_*_{0..3}` for producer queues, `CQ_*_{0..4}` for completion queues, `CP_*` for message bases, LDMA offsets, fence counters, current instruction, and barrier/debug state, plus `ARB_*` for arbitration and credits.
- The presence of `*_ARUSER_31_11`, secure/non-secure properties, and `GLBL_AXCACHE` shows that queue traffic carries AXI/MMU attributes, so this header participates in memory-translation and protection setup as well as scheduling.
- Integration role: code submitting work to MME2 likely programs PQ/CQ/CP registers here, then uses the MME control registers from the companion `mme2_ctrl_regs.h` to describe the actual operation payload.
- Risks and study notes: this file gives only addresses, not bit layouts; consumers need matching masks or rigid helper code. Repeated indexed banks and spec-spelling artifacts like `CHOISE` make copy/paste mistakes plausible, especially when correlating queue, CP, and arbiter registers.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme3_ctrl_regs.h`
- This is the `MME3_CTRL` counterpart to `MME2_CTRL`: same auto-generated MME control surface, rebased to the `0x1E0000` region for a different engine instance.
- The symbol structure is effectively identical to MME2: live `ARCH_*` descriptor programming, `CMD/STATUS/RESET/INTR/PCU` control registers, and four `SHADOW_{0..3}_*` descriptor banks.
- Because the register names and ordering match MME2 closely, integration code can likely share descriptor-construction logic across MME instances and vary only the base register set chosen at compile time or runtime.
- This header therefore defines a second hardware ABI endpoint for the same operation model: tensor geometry, AGU offsets, sync/perf metadata, padding, and rate-limiter state all map one-for-one with the MME2 control file.
- Risks and study notes: the near-isomorphism with `mme2_ctrl_regs.h` is useful for reuse but dangerous for wrong-instance access; review code for accidental cross-engine constant use, especially around shadow-bank offsets and split high/low address registers.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mmu_up_regs.h`
- Compact auto-generated register map for the `MMU_UP` block, exposing top-level MMU enablement, ordering, feature flags, memory sizing/scrambling, interrupt/error capture, credits, and bypass controls.
- Key symbols are `MMU_ENABLE`, `FEATURE_ENABLE`, `FORCE_ORDERING`, `VA_ORDERING_MASK_*`, `LOG2_DDR_SIZE`, `SCRAMBLER`, and `MMU_BYPASS`, which together define translation behavior and memory-access policy.
- Fault handling is explicit: `SPI_MASK/CAUSE`, `PAGE_ERROR_CAPTURE(_VA)`, `ACCESS_ERROR_CAPTURE(_VA)`, and the clear/mask registers provide the observable interface for MMU-related interrupts and captured bad addresses.
- `SLICE_CREDIT`, `PIPE_CREDIT`, and `RAZWI_*` validity/ID registers suggest this block also tracks flow control and special read/write-side conditions, not just address translation.
- Risks and study notes: MMU enable/bypass state is safety-critical, and the ordering masks are split across multiple registers; any caller composing these values needs exact bit-level handling from companion masks or spec text not present here.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic0_qm0_masks.h`
- Auto-generated bitfield definitions for `NIC0_QM0`; unlike the pure address headers, this file exposes actual register semantics for queue-manager configuration, status, arbitration, error handling, clock gating, AXI attributes, and indirect APB access.
- Important fields include global enable/stop/flush bits (`GLBL_CFG0/1`), protection and stop-on-error policy (`GLBL_PROT`, `GLBL_ERR_CFG`), ASID/MMBP attributes for secure and non-secure traffic, queue credit/inflight counters, CP fence/barrier/debug fields, and arbiter credit/fullness/error state.
- This header is the semantic companion to `nic0_qm0_regs.h`: consumers combine `mmNIC0_QM0_*` addresses with these `*_SHIFT`/`*_MASK` definitions to build register values and decode status.
- It also exposes subtle per-register variants, notably specialized `_4` forms for `GLBL_STS1` and `GLBL_MSG_EN`, so software cannot assume every indexed bank has identical bit allocation even when names are similar.
- Risks and study notes: many fields are full-width `VAL_MASK 0xFFFFFFFF`, so range checking must happen elsewhere; spec typos like `CHOISE` are part of the ABI naming and should not be “cleaned up” casually in generated/consuming code.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic0_qm0_regs.h`
- Auto-generated MMIO address map for NIC0 queue-manager instance 0, with a full QMAN layout rooted at `0xCE0000`.
- The structure matches the mask header exactly: `GLBL_*`, `PQ_*_{0..3}`, `CQ_*_{0..4}`, `CP_*`, `ARB_*`, `CGM_*`, rate-limit, AX cache, indirect APB, and error-address registers all exist as concrete MMIO targets.
- Integration role: this is the register-address side of NIC submission/completion/control programming, while `nic0_qm0_masks.h` provides the field packing/unpacking needed to use these addresses safely.
- The repeated banks show the hardware shape clearly: four producer queues, five completion/control contexts, multiple fence counters, and a sizable arbiter/credit matrix for message routing.
- Risks and study notes: because the layout is large and repetitive, instance/base mistakes are easy; pairing the wrong register header with the wrong mask set or confusing it with `MME2_QM` would silently program valid but incorrect addresses.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic0_qm1_regs.h`
- Auto-generated MMIO address map for NIC0 queue-manager instance 1, structurally identical to `nic0_qm0_regs.h` but rebased to `0xCE2000`.
- Every major register family from QM0 is present here with the same symbolic suffixes and relative ordering: global config/status, PQ/CQ banks, CP message/fence/debug state, arbiter credits, CGM/rate-limit, and indirect gateway/error capture.
- The visible one-to-one symbol correspondence means software can study QM0 and QM1 together as the same hardware interface instantiated twice; offset-driven helpers are a better fit than duplicated per-instance logic.
- Integration role: this header provides the second NIC0 QMAN endpoint, enabling independent queue-manager programming for another channel/path while preserving the same programming model as QM0.
- Risks and study notes: the similarity to QM0 is both the feature and the hazard. Without a paired QM1 mask header in the prompt, field semantics must be taken from shared naming/offset structure or external definitions, and wrong-instance register writes would be hard to spot in review.
