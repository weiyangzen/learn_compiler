# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-imc.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-imc.c`
- Purpose: detects and registers OPAL IMC PMU units on PowerNV, maps nest counter memory, and exposes IMC mode/cmd control blocks through debugfs.
- Important symbols/config: `imc_pmu_create()`, `imc_get_mem_addr_nest()`, `opal_imc_counters_probe()`, `disable_nest_pmu_counters()`, `disable_core_pmu_counters()`, DT properties `type`, `size`, `offset`, `chip-id`, `base-addr`, `cb_offset`, constants like `IMC_TYPE_*` and `IMC_DOMAIN_*`.
- Dependencies: OF/DT parsing, OPAL counter stop calls, `init_imc_pmu()`, debugfs, CPU topology helpers, `phys_to_virt()` for firmware-provided counter memory.
- Integration role: probe walks all `IMC_DTB_UNIT_COMPAT` nodes, creates per-domain PMUs, exports nest control registers once under `arch_debugfs_dir/imc`, and suppresses IMC usage entirely in kdump kernels by stopping engines.
- Risks: cleanup is intentionally incomplete on shutdown and partial failures; debugfs writes directly modify BE64 control words in mapped firmware memory; `phys_to_virt()` assumes the counter memory is already mapped and valid.
- Study notes: nest PMUs are the only ones that get explicit memory mapping/debugfs control here; thread PMU registration is contingent on core PMU presence via `unregister_thread_imc()` rollback.
