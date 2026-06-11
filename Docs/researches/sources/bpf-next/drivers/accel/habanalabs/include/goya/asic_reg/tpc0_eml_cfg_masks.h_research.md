# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_eml_cfg_masks.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_eml_cfg_masks.h`
Purpose: auto-generated bitfield definitions for `TPC0_EML_CFG`, which appears to be a TPC debug/trace/emulation configuration block.

Important symbols/configuration: `DBG_CNT_*` controls debug entry/exit, single-step, core reset, and cache invalidation; `DBG_STS_*` reports debug mode and idle causes; large families like `DBG_PADD_*`, `DBG_VPADD_*`, `DBG_SPADD_*`, `DBG_AGUADD_*`, `DBG_AXIHBWADD_*`, `DBG_AXILBWADD_*`, `DBG_SPDATA_*`, and `DBG_AXI*DATA_*` define programmable address/data watchpoints with counters and match thresholds; `RTTCONFIG`, `RTTPREDICATE`, and `RTTTS` configure trace generation and intervals; `DBG_INST_INSERT_*` supports debug instruction injection.

Dependencies/integration role: intended for code that configures low-level TPC debug instrumentation against the corresponding `regs` file. The repeated field families imply arrayed hardware resources even though the masks are per-register-template rather than per-index.

Risks: this surface is powerful and easy to misuse; debug entry/reset/cache invalidation bits can disrupt execution; several enable bits combine with read/write qualifiers, so partial programming may silently monitor the wrong traffic; some symbol naming is slightly irregular (`DBG_AXIHBWDAT_COUNT_MATCH`), which raises generator-quality and caller-attention concerns.

Study notes: this header is best read as a schema for multiple programmable probes. The main conceptual groups are core debug control, address/data watchpoints, runtime trace triggers, and instruction injection.
