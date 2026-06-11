# Research: sources/bpf-next/drivers/edac/edac_mc_sysfs.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/edac_mc_sysfs.c`
- Purpose and integration: sysfs/device-model side of the EDAC MC core; it exposes controller-level counters/config, per-DIMM objects, scrub controls, and module parameters that govern global MC logging/panic/polling behavior.
- Important symbols and dependencies: module params `edac_mc_log_ue`, `edac_mc_log_ce`, `edac_mc_panic_on_ue`, and `edac_mc_poll_msec`; DIMM attrs for label/location/size/type/EDAC mode/counts; controller attrs for counts, size, uptime, max location, reset, and optional `sdram_scrub_rate`; `edac_create_sysfs_mci_device()` registers `mcN`, creates populated DIMM/rank children, and adds debugfs nodes; `edac_mc_sysfs_init()` creates the parent `mc` device on the EDAC bus.
- Risks and study notes: global poll interval writes are rejected below 1000 ms here, which differs from `edac_device_sysfs.c`; scrub-rate visibility is dynamic and entirely backend-dependent via `get_sdram_scrub_rate`/`set_sdram_scrub_rate`; populated DIMMs only are exposed as child devices, so empty slots remain implicit rather than represented as zero-sized objects.
