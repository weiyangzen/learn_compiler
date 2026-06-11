# Research: sources/bpf-next/drivers/crypto/ccree/cc_kernel_regs.h

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_kernel_regs.h`
- Purpose: low-level register/bitfield definitions for the descriptor queue and AXI monitor blocks.
- Important symbols: `CC_DSCRPTR_QUEUE_WORD0..5_*` define the descriptor queue bit layout consumed by `cc_hw_queue_defs.h`. `CC_DSCRPTR_QUEUE_CONTENT_REG_OFFSET` and `CC_DSCRPTR_QUEUE_SRAM_SIZE_REG_OFFSET` are used by request-manager initialization and queue-space checks. `CC_AXIM_MON_COMP_*` is used to count completions.
- Integration role: this is the authoritative bitfield source for software descriptor packing and for runtime queue/AXI monitoring in `cc_request_mgr.c`.
- Dependencies: included by `cc_hw_queue_defs.h`; accessed via register helpers elsewhere.
- Risks: like `cc_host_regs.h`, it is declarative and unforgiving. A wrong field constant corrupts both queue programming and completion accounting.
- Study notes: `DSCRPTR_QUEUE_CONTENT` is used as “free slots” by the request manager, and `AXIM_MON_COMP` is sampled to recover completion counts after interrupts.
