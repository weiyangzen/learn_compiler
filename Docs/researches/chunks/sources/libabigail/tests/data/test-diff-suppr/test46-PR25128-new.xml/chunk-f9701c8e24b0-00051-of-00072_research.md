## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** This chunk is part of a libabigail XML ABI corpus file, likely the “new” side of a suppression/diff regression test based on its path/name. It records 64-bit C89 ABI instructions for an Android common-mainline kernel build, with exported ELF symbols, type graphs, struct layouts, enum values, typedefs, function signatures, variable declarations, and source file provenance.

**Important visible ABI areas:**

- Thermal subsystem:
  - `thermal_helpers.c`: `get_tz_trend`, `get_thermal_instance`, `thermal_zone_get_temp`, `thermal_zone_set_trips`, `thermal_cdev_update`, `thermal_zone_get_slope`, `thermal_zone_get_offset`.
  - `of-thermal.c`: `thermal_trip`, `thermal_zone_of_device_ops`, `of_thermal_get_ntrips`, `of_thermal_is_trip_valid`, `of_thermal_get_trip_points`, sensor register/unregister APIs.
  - `cpu_cooling.c`: `cpufreq_policy`, `cpufreq_governor`, `cpufreq_frequency_table`, `cpufreq_cooling_register`, `of_cpufreq_cooling_register`, `cpufreq_cooling_unregister`.
  - `devfreq_cooling.c`: `devfreq_cooling_power`, `of_devfreq_cooling_register_power`, `of_devfreq_cooling_register`, `devfreq_cooling_register`, `devfreq_cooling_unregister`.

- Device mapper subsystem:
  - Core types include `dm_target`, `target_type`, `mapped_device`, `dm_kobject_holder`, `dm_stats`, `dm_io_client`, `dm_io_request`, `dm_kcopyd_client`, `dm_bufio_client`, and `dm_buffer`.
  - Exported APIs cover uevents, target registration, table/device parsing, per-bio helpers, suspend/resume helpers, queue limits, async I/O, kcopyd copy/zero/callback handling, request queue requeue, kobject release, and bufio cache operations.
  - Notable symbols include `dm_send_uevents`, `dm_path_uevent`, `dm_register_target`, `dm_get_device`, `dm_table_set_type`, `dm_io`, `dm_kcopyd_copy`, `dm_bufio_client_create`, `dm_bufio_read`, `dm_bufio_write_dirty_buffers`, and `dm_bufio_client_destroy`.

- EDAC subsystem:
  - `edac_mc.c` defines large ABI-visible structures such as `mem_ctl_info`, `csrow_info`, `dimm_info`, `rank_info`, `edac_mc_layer`, and `edac_raw_error_desc`.
  - Global variables visible: `edac_op_state`, `edac_mem_types`, `edac_layer_name`.
  - Exported functions cover memory controller allocation/free, lookup, add/delete, error handling, and report status: `edac_mc_alloc`, `edac_mc_free`, `edac_mc_add_mc_with_groups`, `edac_mc_del_mc`, `edac_raw_mc_handle_error`, `edac_mc_handle_error`.
  - `edac_device.c`, `edac_pci.c`, `edac_pci_sysfs.c`, `edac_module.c`, and `wq.c` expose device/pci controller management and workqueue helpers.

- OPP subsystem:
  - Visible chunk starts `drivers/opp/core.c`.
  - Types include `dev_pm_opp`, `dev_pm_opp_supply`, `opp_table`, `dev_pm_set_opp_data`, and `dev_pm_opp_info`.
  - Exported functions visible include `dev_pm_opp_get_voltage`, `dev_pm_opp_get_freq`, `dev_pm_opp_get_level`, `dev_pm_opp_is_turbo`, latency getters, `dev_pm_opp_get_suspend_opp_freq`, `dev_pm_opp_get_opp_count`, and `dev_pm_opp_put_opp_table`.

**Dependencies and configuration:** The XML depends on libabigail’s ABI XML schema conventions: `abi-instr`, `class-decl`, `enum-decl`, `typedef-decl`, `pointer-type-def`, `qualified-type-def`, `function-decl`, `function-type`, `var-decl`, and `type-id-*` cross-references. It embeds absolute kernel source paths under `/ws/android/kernel/aosp/common-mainline/common/...`, tying declarations to headers such as `include/linux/thermal.h`, `include/linux/cpufreq.h`, `include/linux/device-mapper.h`, `include/linux/dm-io.h`, `include/linux/edac.h`, and `include/linux/pm_opp.h`.

**Integration role:** As test data, this file is an ABI snapshot input rather than executable code. Its role is to let libabigail compare old/new ABI XML and validate diff suppression behavior for many exported kernel symbols and layout-sensitive structures.

**Risks and study notes:** The chunk begins and ends mid-document, so XML validity and surrounding test expectations are not visible. Type IDs are local to the full XML document and cannot be interpreted safely without the missing surrounding definitions. Many structs expose precise `size-in-bits` and `layout-offset-in-bits`; even private-looking kernel internals become ABI-relevant here if exported symbols expose or reference them. Declaration-only types, bitfield offsets, anonymous enums/unions, and absolute source paths are all likely important for stable regression tests.
