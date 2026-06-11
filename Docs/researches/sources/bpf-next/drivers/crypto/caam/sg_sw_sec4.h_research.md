# Research: sources/bpf-next/drivers/crypto/caam/sg_sw_sec4.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/caam/sg_sw_sec4.h`
- Purpose: SEC4 scatter-gather abstraction that can emit native SEC4 entries or reuse DPAA2 SG entries when `caam_dpaa2` is active.
- Important symbols/config: `struct sec4_sg_entry`, `dma_to_sec4_sg_one`, `sg_to_sec4_sg`, `sg_to_sec4_set_last`, `sg_to_sec4_sg_last`; native mode uses `cpu_to_caam_dma64/cpu_to_caam32`, DPAA2 mode delegates to `sg_sw_qm2.h`.
- Dependencies/integration/risk: depends on `ctrl.h`, `regs.h`, and DPAA2 helpers; the struct is effectively type-punned to `struct dpaa2_sg_entry` in DPAA2 mode, so ABI/layout compatibility is critical. `print_hex_dump_debug()` makes this path easier to debug but also shows it is performance-sensitive low-level glue.
