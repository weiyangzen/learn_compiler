# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_masks.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_masks.h`
Purpose: bitfield definitions for top-level rotator 0 control/status registers.

Important symbols/configuration: covers enable bits (`ROT0_KMD_MODE_EN`, completion queue enable), AXI/cache/protection controls, error handling (`ROT0_ERR_CFG`, `ROT0_ERR_STATUS`), outstanding/inflight counters for writeback and side buffers, MSS interrupt status/masks, clock gating, pad calculation disable, and mirror structures for `RSB` and `MRSB`. Several fields expose performance/debug counters and occupancy metrics.

Dependencies: pairs directly with `rot0_regs.h`; the descriptor-specific registers from `rot0_desc_regs.h` are separate. Some AXI-facing settings also relate conceptually to `rot0_qm_axuser_nonsecured_regs.h`.

Integration role: this header defines how software controls rotator runtime behavior around completion delivery, buffering, error policy, interrupt routing, and debug/monitoring.

Risks: error/status fields are bit-dense and span several functional domains (rotator HBW/LBW, QMAN). Misprogramming AXI cache/prot or rate-limiter fields could create subtle performance or coherency issues. `KMD_MODE` suggests privileged/driver-only behavior.

Study notes: the duplication between `RSB` and `MRSB` suggests separate side-buffer paths, likely normal and mesh-related. `MSS_SEI_*` and `MSS_SPI_*` indicate multiple interrupt classes reaching the engine wrapper.
