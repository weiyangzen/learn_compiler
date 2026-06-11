# Research: sources/bpf-next/drivers/pmdomain/starfive/jh71xx-pmu.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/starfive/jh71xx-pmu.c`
Purpose: StarFive JH71XX PMU driver implementing power-domain control for JH7110 main PMU and AON PMU/syscon blocks. Important symbols: `struct jh71xx_pmu_match_data`, `struct jh71xx_pmu_dev`, state helpers `jh71xx_pmu_get_state()`/`jh71xx_pmu_set_state()`, JH7110 sequence-based control in `jh7110_pmu_set_state()`, AON bitmap control in `jh7110_aon_pmu_set_state()`, IRQ support via `jh7110_pmu_parse_irq()` and `jh71xx_pmu_interrupt()`, and domain arrays `jh7110_power_domains[]`/`jh7110_aon_power_domains[]`. Dependencies/integration: MMIO platform resource, onecell genpd provider, dt-binding IDs for domain enumeration, optional IRQ for PMU fault/status reporting, and spinlock-protected register sequences. Risks/study notes: the main PMU uses a strict “write domain mask then software encourage magic sequence” protocol; timeout/error reporting is limited to polling `CURR_POWER_MODE`, so hardware sequencing details are the main thing to study.
