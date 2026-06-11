# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme2_ctrl_regs.h

Source group: `group-000992-94ae7341e77c`
Grouped report: `Docs/researches/groups/group-000992-94ae7341e77c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme2_ctrl_regs.h`
- Auto-generated MMIO address map for Gaudi `MME2_CTRL`; it exposes the hardware-programmable descriptor surface for one MME block and should be treated as hardware ABI, not hand-maintained source.
- The `ARCH_*` register group holds the live descriptor: split 64-bit base addresses for tensor roles `S/L/O`, convolution and loop parameters, per-tensor `VALID_ELEMENTS`, `LOOP_STRIDE`, `ROI_SIZE`, `SPATIAL_STRIDES`, AGU ROI/start offsets, sync-object/perf/padding/meta-data fields, and descriptor-side rate-limiter/PCU knobs.
- Control/status registers at `CMD`, `STATUS1`, `RESET`, `QM_STALL`, `INTR_*`, `LOG_SHADOW`, `PCU_RL_*`, `PROT`, and debug counters show that this block is both programmable and observable at runtime, not just a passive descriptor RAM.
- Four `SHADOW_{0..3}_*` banks duplicate the descriptor layout, likely for queued/captured descriptor state; integration code can reuse the same field ordering when targeting live vs shadow windows, but must substitute the correct base addresses.
- Risks and study notes: many fields encode `*_MINUS_1`, high/low address halves, and repeated `LOCAL`/`REMOTE` AGU variants, so off-by-one and wrong-window bugs are easy; there are no bit masks here, so field packing logic must come from companion headers or handwritten shifts elsewhere.
