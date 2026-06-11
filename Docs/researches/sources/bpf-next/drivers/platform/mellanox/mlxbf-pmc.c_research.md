# Research: sources/bpf-next/drivers/platform/mellanox/mlxbf-pmc.c

Source group: `group-003074-56b1fa31b4a9`
Grouped report: `Docs/researches/groups/group-003074-56b1fa31b4a9_research.md`

## `sources/bpf-next/drivers/platform/mellanox/mlxbf-pmc.c`
- Purpose: BlueField Performance Monitoring Counter driver exposing many SoC block counters/registers via hwmon/sysfs, with optional secure-register access through SiP SMC calls.
- Important symbols:
  - Global context `static struct mlxbf_pmc_context *pmc;` holds block inventory, event-set selection, secure-access mode, and sysfs groups.
  - `mlxbf_pmc_{secure_read,secure_write,read,write}` abstract direct MMIO vs firmware-mediated register access.
  - Event lookup is entirely table-driven through large `mlxbf_pmc_events` arrays and `mlxbf_pmc_event_list()`.
  - Counter programming/reading paths:
    - generic perfmon: `mlxbf_pmc_program_counter()`, `mlxbf_pmc_read_counter()`, `mlxbf_pmc_read_event()`
    - L3 cache special-case: `mlxbf_pmc_program_l3_counter()`, `mlxbf_pmc_read_l3_counter()`, `mlxbf_pmc_read_l3_event()`
    - CRSPACE special-case: `mlxbf_pmc_program_crspace_counter()`, `mlxbf_pmc_clear_crspace_counter()`, `mlxbf_pmc_read_crspace_*()`
  - Sysfs plumbing is generated per block by `mlxbf_pmc_create_groups()`, `mlxbf_pmc_init_perftype_counter()`, and `mlxbf_pmc_init_perftype_reg()`.
- Dependencies/configuration:
  - ACPI HIDs select event-set generation: `MLNXBFD0`/`1`/`2` map to BF1/BF2/BF3.
  - Block topology and per-block metadata come from firmware properties: `block_num`, `block_name`, per-block `u64[4]` descriptors, plus optional `tile_num`, `apt_enable`, `llt_enable`, `mss_enable`, `sec_reg_block`.
  - Service UUID/version are validated before using secure SMC register access.
- Integration role:
  - Registers as hwmon device `"bfperf"` with one sysfs subgroup per PMC block; groups are named from `block_name[]`.
  - Filters blocks dynamically based on tile count and enable bitmaps before mapping/registering them.
- Risks:
  - `pmc` is global, so multi-device support is not really modeled.
  - Block classification relies on substring matching order (`strstr()`); naming changes in firmware properties can silently alter behavior.
  - `mlxbf_pmc_event_list_show()` appends with `strcat()` into the sysfs buffer and truncates at `PAGE_SIZE`; long event lists are only partially visible.
  - Access policy differences between secure and direct modes can change failure behavior (`-EACCES`/`-EINVAL` via SMC vs bus faults avoided by range checks).
- Study notes:
  - This file is mostly a metadata-driven sysfs generator around a few hardware programming patterns.
  - The event tables are the visible hardware taxonomy; useful starting point for understanding BlueField PMC block naming.
