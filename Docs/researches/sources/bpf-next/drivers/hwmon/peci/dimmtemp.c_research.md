# Research: sources/bpf-next/drivers/hwmon/peci/dimmtemp.c

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/peci/dimmtemp.c`
Purpose: auxiliary PECI hwmon client exposing DIMM temperature and threshold sensors per populated DIMM, with delayed detection to tolerate late memory training.

- Important symbols: `struct peci_dimmtemp`; `check_populated_dimms()` probes `PECI_PCS_DDR_DIMM_TEMP` and builds `dimm_mask`; `update_thresholds()` uses family-specific `read_thresholds_*()` callbacks; `create_dimm_temp_info()` allocates labels and registers hwmon only once useful DIMMs are known.
- Configuration/dependencies: depends on auxiliary bus, PECI CPU helpers, workqueues, bitmaps, devm delayed work, per-platform PCI/MMIO threshold reads.
- Integration role: matches auxiliary IDs like `peci_cpu.dimmtemp.spr`; may defer full hwmon registration by scheduling `detect_work` every 5 seconds until DIMM presence stabilizes.
- Risks: probe can succeed without registering hwmon yet if detection is deferred; all-zero or all-`-EINVAL` cases are ambiguous between “no DIMMs” and “boot not finished”; thresholds and DIMM indexing are highly platform-specific.
- Study notes: good example of asynchronous sensor discovery layered on hwmon; unlike `cputemp`, visibility is driven by a populated-DIMM bitmap discovered at runtime.
