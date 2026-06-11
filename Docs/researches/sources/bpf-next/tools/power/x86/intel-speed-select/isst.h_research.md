# Research: sources/bpf-next/tools/power/x86/intel-speed-select/isst.h

Source group: `group-004567-c7b832fd48cb`
Grouped report: `Docs/researches/groups/group-004567-c7b832fd48cb_research.md`

## `sources/bpf-next/tools/power/x86/intel-speed-select/isst.h`
- Purpose: shared contract for the Intel Speed Select toolset. It defines command constants, platform limits, public structs, and the backend ops vtable used across all C sources in this subset.
- Important symbols/config: mailbox/MMIO command IDs (`CONFIG_TDP_*`, `CONFIG_CLOS_*`, `READ_PM_CONFIG`, `WRITE_PM_CONFIG`), platform maxima (`MAX_PACKAGE_COUNT`, `MAX_DIE_PER_PACKAGE`, `MAX_PUNIT_PER_DIE`), and the core data model: `isst_id`, `isst_pkg_ctdp`, `isst_pkg_ctdp_level_info`, `isst_pbf_info`, `isst_fact_info`, `isst_clos_config`, `isst_platform_ops`.
- Dependencies: pulls in `<linux/isst_if.h>` for kernel ABI definitions and reuses scheduler CPU-set types. The macros `BIT`, `BIT_ULL`, `GENMASK`, `GENMASK_ULL` are local substitutes also mirrored elsewhere in the repo.
- Integration role: this header is the stable seam between the CLI, display, daemon, and both hardware backends. Almost every cross-file function visible in this work item is declared here.
- Risks: some rough edges are visible in the API surface: typo `pbf_acticated`, typo in declaration `int vale`, and `BIT(x)` uses signed-int shifting semantics. Fixed-size topology limits hard-code assumptions into caches and daemon tables.
- Study notes: read `struct isst_platform_ops` together with `isst-core.c`; that pair defines the intended abstraction cleanly. `TRL_MAX_LEVELS` and related ABI-dependent array sizes come from `linux/isst_if.h`, not this subset.
