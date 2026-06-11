# Research: sources/bpf-next/drivers/soc/samsung/gs101-pmu.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/samsung/gs101-pmu.c`
- Purpose/integration: GS101/Tensor PMU backend; defines large regmap-readable/writeable ranges for PMU exposure and publishes `gs101_pmu_data` with `pmu_secure`/`pmu_cpuhp` enabled so the shared Exynos PMU layer can use secure accessors.
- Key details/risks: Secure helpers `tensor_sec_reg_write/read/update_bits` marshal PMU writes through SMC `0x82000504`; `tensor_set_bits_atomic()` uses hardware set/clear addressing for PMU_ALIVE registers and `tensor_is_atomic()` exempts a few offsets. Risks are hardware-coupled range tables and the narrow exception list for atomic-vs-RMW decisions, since a wrong choice could race with other PMU masters.
