# Research: sources/bpf-next/drivers/infiniband/hw/irdma/protos.h

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/protos.h`
- Purpose: declaration hub for the lower-level shared “sc” and CQP/HMC/stat/VSI interfaces used by this driver layer.
- Important symbols: bring-up (`irdma_sc_dev_init`, `irdma_cfg_fpm_val`, `irdma_sc_static_hmc_pages_allocated`), queue/event ops (`irdma_cqp_ceq_cmd`, `irdma_cqp_aeq_cmd`), stats/QoS helpers, QP suspend/resume, and connection termination hooks.
- Dependencies: included by generic control code (`hw.c`), HMC/PBLE code, and likely hidden source files implementing the hardware-specific command engine.
- Integration role: this header defines most of the boundary between the Linux-facing driver half and the shared hardware control logic.
- Risks/study notes: many functions here are the real side-effecting primitives behind the wrappers in this subset; tracing initialization requires correlating `hw.c` calls with these declarations.
