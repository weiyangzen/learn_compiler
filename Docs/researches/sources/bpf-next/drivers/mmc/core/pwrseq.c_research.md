# Research: sources/bpf-next/drivers/mmc/core/pwrseq.c

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/pwrseq.c`
- Purpose: registry and dispatch layer for MMC power-sequence providers referenced from device tree.
- Important symbols/configuration: global `pwrseq_list` with `pwrseq_list_mutex`; `mmc_pwrseq_alloc()` resolves `mmc-pwrseq` phandle and grabs a module ref; `mmc_pwrseq_pre_power_on()`, `post_power_on()`, `power_off()`, `reset()` forward to provider ops; `mmc_pwrseq_register()/unregister()` manage provider membership.
- Dependencies: device tree (`of_parse_phandle`, `device_match_of_node`), module refcounting, and `struct mmc_pwrseq` defined in `pwrseq.h`.
- Integration role: decouples generic host/card logic from board- or device-specific power/reset sequencing implementations.
- Risks: hosts get `-EPROBE_DEFER` until the matching provider registers; only a DT-backed lookup path is present here.
- Study notes: this file is the small dispatcher; the real sequencing behavior lives in provider drivers.
