# Research: sources/bpf-next/drivers/memory/tegra/tegra30.c

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra30.c`
- Purpose: Tegra30 MC SoC description plus ICC-based latency-allowance tuning logic.
- Important symbols: `tegra30_mc_emem_regs[]` enumerates MC EMEM timing registers saved/used elsewhere; `tegra30_mc_clients[]` adds `fifo_size` metadata and LA/SMMU register mapping; `tegra30_mc_tune_client_latency()` converts requested bandwidth into per-client latency allowance ticks; `tegra30_mc_icc_set()` and `tegra30_mc_icc_aggreate()` wire that into the interconnect framework; `tegra30_mc_soc` exports the final descriptor.
- Dependencies: DT binding IDs, generic Tegra MC/SMMU code, Linux ICC framework, and register definitions from `mc.h`.
- Integration role: unlike newer Tegra SoCs that delegate to BPMP, Tegra30 computes latency allowance directly in-kernel from ICC bandwidth requests and writes LA registers per client.
- Risks: `client = &mc->soc->clients[src->id]` assumes ICC node IDs match array indexes, which is stronger than matching `.id`; the typo `tegra30_mc_icc_aggreate` is harmless but notable; FIFO-size-based tuning is heuristic and encoded from TRM guidance.
- Study notes: this file is the policy counterpart to `tegra30-emc.c`; MC-side arbitration tuning and EMC-side clock tuning are separate but coupled through shared rate/bandwidth assumptions.
