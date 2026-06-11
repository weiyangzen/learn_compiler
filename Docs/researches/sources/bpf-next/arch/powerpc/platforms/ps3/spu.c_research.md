# Research: sources/bpf-next/arch/powerpc/platforms/ps3/spu.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/ps3/spu.c`
- Purpose: PS3 backend for SPU management and privileged register operations. It constructs/enables logical SPEs through LV1, maps their areas, sets up interrupts, and installs `spu_management_ops`/`spu_priv1_ops`.
- Important symbols/config: `struct spu_pdata` caches LV1 resource ids, mapped addresses, and cached priv1 state; `construct_spu()`, `enable_spu()`, `ps3_create_spu()`, and `ps3_destroy_spu()` drive lifecycle. `struct spe_shadow` models the read-only shadow page layout used for fault/status reads.
- Dependencies/integration: consumes SPU resource ids from repository helpers, calls LV1 SPE hypercalls, maps areas with `ioremap*`, sets interrupts via `ps3_spe_irq_setup()`, and plugs into generic SPU core through global `spu_priv1_ops` and `spu_management_ops`.
- Risks/study notes: `ps3_create_spu()` busy-waits until shadow `spe_execution_status` becomes `SPE_EX_STATE_EXECUTED` with no timeout. Several priv1 ops are stubs/no-ops because PS3 LV1 does not expose equivalent functionality. Cleanup path calls `BUG_ON` on disable/destruct failures, so lifecycle errors are fatal.
