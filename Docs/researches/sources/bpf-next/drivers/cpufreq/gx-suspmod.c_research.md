# Research: sources/bpf-next/drivers/cpufreq/gx-suspmod.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/gx-suspmod.c`
- Purpose: cpufreq driver for Cyrix MediaGX / NatSemi Geode using suspend modulation rather than true PLL frequency switching.
- Important symbols: `struct gxfreq_params`, module params `pci_busclk`, `max_duration`, `stock_freq`, `gx_validate_speed()`, `gx_set_cpuspeed()`, `cpufreq_gx_verify()`, `cpufreq_gx_target()`.
- Hardware path: computes effective frequency from ON/OFF suspend modulation durations, programs chipset PCI config registers (`PCI_MODOFF`, `PCI_MODON`, `PCI_SUSCFG`, etc.), and wraps hardware changes in cpufreq transition begin/end notifications.
- Dependencies: PCI config access, Cyrix CPU helpers, cpufreq core transition APIs.
- Integration role: legacy no-auto-dynamic-switching driver without freq tables; it implements custom `verify`/`target`.
- Risks: frequency is approximate and derived from ratios. Driver uses global singleton state, CPU0-only assumptions, and direct chipset programming under local IRQ disable. `max_duration` materially changes minimum reachable effective frequency and latency.
- Study notes: this driver is useful for seeing a non-table cpufreq driver that still integrates correctly with transition notifications.
