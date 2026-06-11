# Research: sources/bpf-next/drivers/memory/tegra/tegra186-emc.c

Source group: `group-002276-63dc7a39f964`
Grouped report: `Docs/researches/groups/group-002276-63dc7a39f964_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra186-emc.c`
Purpose: External Memory Controller driver for Tegra186+ platforms that delegates DVFS/BW policy to BPMP firmware and exposes EMC as an interconnect provider.

Important symbols/configuration:
- `struct tegra186_emc`: driver state holding BPMP handle, EMC/DBB clocks, DVFS pairs, debugfs state, and ICC provider.
- `tegra186_emc_get_emc_dvfs_latency()`: fetches DVFS `(freq, latency)` pairs via `MRQ_EMC_DVFS_LATENCY`, initializes debugfs min/max, and constrains the EMC clock range.
- Debugfs files: `available_rates`, `min_rate`, `max_rate`.
- `tegra186_emc_interconnect_init()`: creates two ICC nodes, `TEGRA_ICC_EMC` and `TEGRA_ICC_EMEM`, and links them.
- `tegra186_emc_probe()`: gets BPMP, clocks, optional DBB clock, populates DVFS/debugfs, advertises BPMP support back to the parent MC, and initializes ICC.
- OF match table is gated by per-SoC `CONFIG_ARCH_TEGRA_*_SOC`.

Dependencies:
- BPMP RPC APIs (`soc/tegra/bpmp.h`) and MRQs `MRQ_EMC_DVFS_LATENCY` / `MRQ_BWMGR_INT`.
- Clock framework for rate-range enforcement.
- ICC provider APIs; aggregation callback is reused from the parent MC SoC descriptor.

Integration role:
- Child platform driver under the MC node. It bridges Linux EMC clock management and interconnect requests to BPMP firmware.
- The parent MC driver later uses `mc->bpmp` and `mc->bwmgr_mrq_supported` when servicing BW requests.

Risks:
- `tegra186_emc_icc_set_bw()` is intentionally a no-op; effective bandwidth control depends on the parent MC driver forwarding requests to BPMP later.
- The driver stores the BPMP reference into `mc->bpmp` from the child probe path; if probe/remove ordering changes, parent/child lifetime coupling matters.
- Debugfs rate setters only accept exact firmware-advertised frequencies.

Study notes:
- The control split is important: EMC owns the clock/debugfs/ICC provider endpoint, but BPMP decides the actual frequency.
- Compare with `tegra20-emc.c` and `tegra210-emc-core.c` to see the shift from direct register programming to firmware-managed DVFS.
