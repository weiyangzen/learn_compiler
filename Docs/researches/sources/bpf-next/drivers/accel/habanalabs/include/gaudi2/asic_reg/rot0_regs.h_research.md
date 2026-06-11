# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_regs.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_regs.h`
Purpose: top-level register address map for rotator 0 wrapper/control block.

Important symbols/configuration: addresses exist for KMD mode, completion queue setup, AXI behavior, error status, writeback controller (`WBC_*`), side buffers (`RSB_*`, `MRSB_*`), MSS halt/interrupt status/masks, padding control, QMAN config, clock enable, and final MSS status. This is the address companion to `rot0_masks.h`.

Dependencies: field decoding comes from `rot0_masks.h`; job-specific programming is in `rot0_desc_regs.h`; submission infrastructure is in `rot0_qm_regs.h`.

Integration role: software likely touches this block to enable the engine, configure completion/writeback behavior, inspect errors, and monitor wrapper-side buffers around the datapath.

Risks: wrapper controls sit near error/status logic, so accidental writes can change both datapath and observability. This block appears small but high-impact.

Study notes: if studying the rotator stack, start here plus `rot0_masks.h` for operational knobs, then move to `rot0_desc_regs.h` for per-job payload, then `rot0_qm_*` for queueing and firmware support.
