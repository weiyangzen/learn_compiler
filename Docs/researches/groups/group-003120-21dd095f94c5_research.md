## `sources/bpf-next/drivers/ras/amd/atl/map.c`
- Purpose: builds a decoded DRAM address map in `struct addr_ctx` by reading Data Fabric map registers, selecting the active map/offset, deriving interleave topology, and validating that the map is self-consistent before later address translation.
- Important symbols: `get_address_map()` is the public entry; `get_address_map_common()` finds the coherent-station map and normalized offset; `get_global_map_data()` derives `intlv_mode`, interleave bit position, die/socket counts, and total interleave width; `validate_address_map()` rejects illegal combinations.
- Revision handling is central: almost every helper switches on global `df_cfg.rev` and uses different register layouts for `DF2`, `DF3`, `DF3p5`, `DF4`, and `DF4p5`. `df4p5_get_intlv_mode()` also remaps some encoded modes by adding `0x20` to make them unique.
- Dependencies: relies on `internal.h` types/globals, `FIELD_GET`, many bitfield macros from `reg_fields.h`, and hardware accessors such as `df_indirect_read_instance()` / `df_indirect_read_broadcast()`.
- Integration role: this is the core “map discovery” layer for ATL’s software translation path. `system.c` prepares `df_cfg`; later address-conversion code can only work if `ctx->map` here is correct.
- Risks: register-programming assumptions are rigid, so unexpected firmware encodings return `-EINVAL`; `find_normalized_offset()` assumes enabled offsets are strictly increasing; remap arrays are partially filled depending on revision and can contain sentinel `0xFF` values.
- Study notes: pay attention to the differences between `base/limit/ctl/intlv` sources per DF revision and to the split between map selection (`find_normalized_offset`) and topology derivation (`calculate_intlv_bits`).

## `sources/bpf-next/drivers/ras/amd/atl/prm.c`
- Purpose: minimal PRM plumbing for normalized-address to system-address translation via ACPI Platform Runtime Mechanism handlers.
- Important symbols: packed `struct norm_to_sys_param_buf` matches the firmware ABI; `prm_umc_norm_to_sys_addr()` fills it and calls `acpi_call_prm_handler(norm_to_sys_guid, &p_buf)`.
- Dependencies: `internal.h` for `norm_to_sys_guid`; `<linux/prmt.h>` for PRM support; kernel ACPI PRM runtime.
- Integration role: `umc.c` tries this path first in `convert_umc_mca_addr_to_sys_addr()`, and `system.c` can force PRM-only mode on newer platforms.
- Risks: return type is `unsigned long`, but failures return negative errno values encoded in the same type; callers must use `IS_ERR_VALUE()`. The out-buffer pointer is a live kernel pointer passed to firmware-facing infrastructure, so ABI layout must remain exact.
- Study notes: this file is intentionally tiny because the policy decision of when PRM is required lives in `system.c`, not here.

## `sources/bpf-next/drivers/ras/amd/atl/reg_fields.h`
- Purpose: central register field catalog for ATL, defining revision-specific `GENMASK`/`BIT` constants used to decode Data Fabric and UMC configuration registers.
- Important symbols: masks for coherent-station IDs, destination fabric IDs, DRAM base/limit/offset fields, interleave mode/address/die/socket fields, hash controls, remap controls, and revision-detection fields.
- The naming convention matters: shared layouts use `DF_` or the earliest matching revision prefix, which keeps decode code in `map.c` and `system.c` readable.
- Dependencies: standard kernel bit macros such as `GENMASK()` and `BIT()`.
- Integration role: nearly every ATL source here consumes these constants through `FIELD_GET()`/`FIELD_PREP()`, so this header is effectively the ABI between ATL logic and hardware register layouts.
- Risks: comments show one apparent typo in the DF3/DF3p5 destination-fabric-id documentation block, but the code-visible masks are what matter. Any incorrect mask here silently corrupts all higher-level decoding.
- Study notes: treat this as the authoritative hardware-layout map for the subset; understanding ATL flow usually means tracing from a helper in `map.c` or `system.c` back to the specific field macro used here.

## `sources/bpf-next/drivers/ras/amd/atl/system.c`
- Purpose: discovers system-wide Data Fabric configuration once, including revision, ID masks/shifts, DRAM-hole base, map count, and special platform quirks.
- Important symbols: `get_df_system_info()` is the main initializer; `determine_df_rev()` chooses between legacy DF probing, DF4/DF4.5 probing, and PRM-only mode; `determine_node_id()` composes socket/die inputs into `ctx->node_id`.
- Revision logic is layered: pre-DF4 systems are inferred by probing older mask registers; DF4 vs DF4p5 is split using `DF_MINOR_REVISION`; special IDs set `socket_id_shift_quirk` or `heterogeneous`, with MI300 also calling `get_umc_info_mi300()`.
- Dependencies: `internal.h`, `reg_fields.h` masks, indirect DF register accessors, ACPI PRM APIs, and MI300 helpers in `umc.c`.
- Integration role: this file populates global `df_cfg`, which drives all later register decodes in `map.c`, address conversion in `umc.c`, and PRM fallback behavior.
- Risks: heavy dependence on global mutable state; `apply_node_id_shift()` rewrites masks/shifts in place, so later code must assume postprocessed values; failure to detect revision resets `df_cfg.rev` to `UNKNOWN` and can disable the software path.
- Study notes: the key mental model is that ATL first determines platform class here, then every later file branches on `df_cfg.rev` and `df_cfg.flags`.

## `sources/bpf-next/drivers/ras/amd/atl/umc.c`
- Purpose: handles UMC-topology-specific pieces of address translation, especially MI300 DRAM-address-to-normalized-address reconstruction and row retirement.
- Important symbols: `get_umc_info_mi300()` reads static hashing/bit-placement registers; `convert_dram_to_norm_addr_mi300()` reverses bank/PC hashing and reconstructs the normalized address; `convert_umc_mca_addr_to_sys_addr()` is the top-level translator used by other RAS code.
- MI300-specific data is cached globally in `addr_hash` and `bit_shifts`, assuming all nodes/UMCs are identically programmed; `umc_coh_st_map[]` maps UMC instance IDs to coherent-station IDs.
- Dependencies: `internal.h`, SMN access via `amd_smn_read()`, topology helpers, PRM wrapper in `prm.c`, and the software translation fallback `norm_to_sys_addr()` declared elsewhere.
- Integration role: bridges x86 MCA error records (`struct atl_err`) to system physical addresses for both runtime translation and row retirement; `fmpm.c` consumes both `amd_convert_umc_mca_addr_to_sys_addr()` and `amd_retire_dram_row()`.
- Risks: MI300 logic assumes fixed hardware mappings and identical per-UMC programming; if those assumptions fail, the cached global decode becomes wrong system-wide. Error returns are again multiplexed through `unsigned long`.
- Study notes: focus on the address format comments and the two-stage flow: MCA/DRAM address to normalized address here, then normalized address to SPA via PRM or software ATL.

## `sources/bpf-next/drivers/ras/amd/fmpm.c`
- Purpose: implements a FRU Memory Poison Manager that records persistent CPER-based poison metadata per FRU, retires affected memory rows, and exposes stored entries through debugfs.
- Important symbols: packed CPER-like structs `cper_sec_fru_mem_poison`, `cper_fru_poison_desc`, and `fru_rec`; init path `fru_mem_poison_init()`; runtime notifier `fru_handle_mem_poison()`; persistence helpers `get_saved_records()`, `save_new_records()`, and `update_record_on_storage()`.
- Configuration/state: module parameter `max_nr_entries`; per-system limits `max_nr_fru`, `spa_nr_entries`, `max_rec_len`; persistent cache in `fru_records`; translated SPA cache in `spa_entries`; synchronization via `fmpm_update_mutex`.
- Dependencies: ACPI ERST (`erst_*`), CPER types, x86 MCE notifier chain, ATL conversion/retirement APIs from `drivers/ras/ras.c` and `amd/atl`, topology/PPIN helpers, and RAS debugfs root.
- Integration role: this sits above ATL. ATL translates/retire addresses; FMPM groups them by FRU/socket, persists them across boots, replays retirements on startup, and publishes a debugfs table of FRU entries plus translated SPAs.
- Risks: the design is intentionally MI300-biased and documents that limitation; record ABI is locally defined, not shared from a standard header; failure to persist any initial record aborts init; address deduping masks out MI300 column bits and `row[13]`, which is correct only for the encoded row-retirement model here.
- Study notes: read the implementation notes first, then trace the lifecycle: boot-time record allocation/init, restore from ERST, runtime MCE ingestion, record dedupe/update, and later debugfs visibility.

## `sources/bpf-next/drivers/ras/cec.c`
- Purpose: collects correctable memory errors by PFN, ages them with a simple decay scheme, and soft-offlines pages that exceed an error threshold.
- Important symbols: global `ce_arr` page-backed sorted array; `cec_add_elem()` for insertion/update/offline; `do_spring_cleaning()` for decay; MCE notifier `cec_notifier()`; debugfs setters and array dump.
- Data structure: each `u64` packs PFN, 2-bit decay generation, and count bits. The array stays sorted by PFN for binary search, while eviction uses the smallest combined decay/count value as an LRU-like heuristic.
- Dependencies: x86 MCE decode chain, memory failure APIs, workqueues for periodic decay, and RAS debugfs root.
- Integration role: generic RAS page-offlining helper, separate from AMD ATL/FMPM. `ras.c` parses the `ras=cec_disable` boot parameter that controls this module.
- Risks: the structure favors simplicity over sophistication; deletions and insertions use `memmove()` over a whole page, which is acceptable but O(n). `del_lru_elem_unlocked()` returns `PFN(ca->array[min_idx])` after deletion/memmove, which makes the returned PFN potentially stale or wrong, though current callers mostly ignore it.
- Study notes: the key behavior is thresholding on repeated correctable errors within the same physical page, with both time-based decay and insertion-count-based spring cleaning.

## `sources/bpf-next/drivers/ras/debugfs.c`
- Purpose: provides the shared `/sys/kernel/debug/ras` root and a small “daemon active” tracer file used to count userspace consumers.
- Important symbols: `ras_get_debugfs_root()`, `ras_userspace_consumers()`, `ras_add_daemon_trace()`, and `ras_debugfs_init()`.
- Dependencies: debugfs, seq_file helpers, and atomic counters.
- Integration role: other RAS modules such as `cec.c` and `fmpm.c` hang their per-feature debugfs files under the root returned here.
- Risks: `trace_show()` prints nothing; the file is purely side-effectful for open/release counting. `ras_add_daemon_trace()` checks `IS_ERR(fentry)` even though `debugfs_create_file()` more commonly returns `NULL` on failure, so some failure modes may slip through.
- Study notes: this is infrastructure, not policy. The only shared mutable state is `trace_count`.

## `sources/bpf-next/drivers/ras/debugfs.h`
- Purpose: tiny public header for the RAS debugfs root accessor.
- Important symbols: `ras_get_debugfs_root()` declaration, with a stubbed inline `NULL` implementation when `CONFIG_DEBUG_FS` is disabled.
- Dependencies: `<linux/debugfs.h>` and Kconfig’s `CONFIG_DEBUG_FS`.
- Integration role: lets RAS submodules compile without ifdef noise while still safely doing nothing when debugfs is unavailable.
- Risks: none beyond the obvious `NULL` root handling requirement for callers.
- Study notes: useful as an example of the kernel’s common “real function or inline stub” pattern.

## `sources/bpf-next/drivers/ras/ras.c`
- Purpose: top-level RAS glue for tracepoints plus optional ATL decoder registration/dispatch when `CONFIG_AMD_ATL` is enabled.
- Important symbols: ATL registration hooks `amd_atl_register_decoder()`, `amd_atl_unregister_decoder()`, `amd_convert_umc_mca_addr_to_sys_addr()`; event logging helpers `log_non_standard_event()` and `log_arm_hw_error()`; `ras_init()` and boot-param parser `parse_ras_param()`.
- Dependencies: RAS tracepoints, CPER ARM structures, debugfs infrastructure, and optional ATL types/functions.
- Integration role: provides the exported indirection point that ATL registers into so higher-level code like FMPM can call a stable symbol without directly depending on ATL’s module internals.
- Risks: `amd_atl_umc_na_to_spa` is a global function pointer with minimal synchronization; comments explicitly assume it is effectively write-once except for testing. Without registration, callers get `-EINVAL`.
- Study notes: the ATL bridge here is deliberately small; most of this file is generic RAS initialization and tracepoint plumbing.

## `sources/bpf-next/drivers/regulator/88pg86x.c`
- Purpose: simple I2C regulator driver for Marvell 88PG867/88PG868 with two buck converters.
- Important symbols: `pg86x_ops`; voltage tables via `pg86x_buck1_ranges` and `pg86x_buck2_ranges`; descriptor array `pg86x_regulators`; probe `pg86x_i2c_probe()`.
- Dependencies: regulator core helpers, regmap over I2C, OF match table, and the I2C device table.
- Integration role: enabled by `CONFIG_REGULATOR_88PG86X` and built as `88pg86x.o` from the regulator Makefile.
- Risks: probe initializes a regmap but never assigns it into `struct regulator_config`, so `devm_regulator_register()` receives no `config.regmap` even though ops use regmap-backed helpers. Based on visible code, that looks like a functional bug.
- Study notes: otherwise this is a straightforward modern descriptor-driven regulator driver with linear-range selectors.

## `sources/bpf-next/drivers/regulator/88pm800-regulator.c`
- Purpose: platform regulator driver for Marvell 88PM800 PMIC, registering 5 bucks and 19 LDOs with mixed linear-range and table-based voltage selection.
- Important symbols: `struct pm800_regulator_info`, macro generators `PM800_BUCK`/`PM800_LDO`, voltage tables/ranges, and `pm800_regulator_probe()`.
- Dependencies: regulator core, `mfd/88pm80x.h`, parent `pm80x_chip`/platform data, and regmap supplied by the MFD power subchip.
- Integration role: consumes MFD-provided register access and optional platform init data, then exposes PMIC rails through the regulator framework.
- Risks: probe validates `pdata->num_regulators` against the count of non-NULL slots in `pdata->regulators`, but otherwise assumes the array shape matches `PM800_ID_*`; some DVC-capable registers exist in the constants but this file only models ordinary regulator operations.
- Study notes: the macro expansion is worth reading carefully because it encodes descriptor naming, OF matching, register selection, and enable bits in one place.

## `sources/bpf-next/drivers/regulator/88pm8607.c`
- Purpose: regulator driver for Marvell 88PM8607, plus a companion `PREG` current regulator for PM8606, using table-based voltage selectors and optional DVC apply bits.
- Important symbols: `struct pm8607_regulator_info`, many `*_table` / `*_suspend_table` arrays, macros `PM8606_PREG`, `PM8607_DVC`, `PM8607_LDO`, and `pm8607_regulator_probe()`.
- Dependencies: regulator core, `mfd/88pm860x.h`, parent chip data, platform resources identifying which regulator instance is being probed, and regmap from either primary or companion chip.
- Integration role: one platform driver handles multiple logical regulator devices, selecting a descriptor either from the resource start address or, for PM8606, defaulting to the single preregulator.
- Risks: `pm8607_list_voltage()` doubles returned voltage when `slope_double` is set, which is unusual naming because it changes the exposed voltage table, not just ramp slope. `info->slope_double` is stored in static descriptor data and modified at probe time, so multiple devices with differing `buck3_double` settings would share mutated global state.
- Study notes: the suspend tables are stored but unused in the visible code; they likely matter to consumers elsewhere, but no behavior here references them directly.

## `sources/bpf-next/drivers/regulator/88pm886-regulator.c`
- Purpose: regulator driver for Marvell 88PM886, registering 16 LDOs and 5 bucks through a secondary I2C page/regmap.
- Important symbols: `pm886_regulator_regmap_config`, `pm886_ldo_ops`, `pm886_buck_ops`, voltage tables/ranges, `pm886_regulators[]`, and `pm886_regulator_probe()`.
- Dependencies: `mfd/88pm886.h`, parent `pm886_chip`, a dummy I2C client created at `addr + PM886_PAGE_OFFSET_REGULATORS`, and regulator core.
- Integration role: the MFD parent owns the base client; this driver opens the regulators register page and then bulk-registers descriptors against that dedicated regmap.
- Risks: descriptors are mutable global structs without explicit `.owner`, though regulator core may not require it for all drivers. Probe uses a C99 loop declaration (`for (int i = 0; ... )`), which is fine in current kernel style but worth noting when comparing with older drivers in this subset.
- Study notes: unlike `88pg86x.c`, this driver correctly wires the regmap into `struct regulator_config` before registration.

## `sources/bpf-next/drivers/regulator/Kconfig`
- Purpose: Kconfig menu for the regulator subsystem, including core framework options and per-driver build switches.
- Important symbols/config: top-level `menuconfig REGULATOR`; debug option `REGULATOR_DEBUG`; per-driver options `REGULATOR_88PG86X`, `REGULATOR_88PM800`, `REGULATOR_88PM8607`, `REGULATOR_88PM886`, `REGULATOR_AAT2870`, and many others.
- Dependencies are expressed declaratively: the Marvell drivers here depend on `I2C`, `MFD_*`, or `MFD_*_PMIC` symbols, and some select helper subsystems like `REGMAP_I2C`.
- Integration role: this file is the build-time entry point tying the visible regulator driver sources into kernel configuration and module naming.
- Risks: some options are tightly constrained, e.g. `REGULATOR_88PM8607` depends on `MFD_88PM860X=y`, preventing modular combination. This is intentional but easy to miss when debugging missing builds.
- Study notes: for this subset, cross-check each driver’s `CONFIG_` symbol here against the `Makefile` object mapping.

## `sources/bpf-next/drivers/regulator/Makefile`
- Purpose: maps `CONFIG_REGULATOR*` symbols to built objects for the regulator subsystem.
- Important symbols/config: core framework objects under `CONFIG_REGULATOR`; targeted mappings for `88pg86x.o`, `88pm800-regulator.o`, `88pm8607.o`, `88pm886-regulator.o`, `aat2870-regulator.o`, and `ab8500-ext.o`; debug builds add `-DDEBUG` via `ccflags-$(CONFIG_REGULATOR_DEBUG)`.
- Integration role: pairs directly with `Kconfig`; if a config symbol is enabled, the corresponding driver object is compiled into the regulator subtree.
- Risks: `CONFIG_REGULATOR_88PM8607` maps to `88pm8607.o`, matching the source filename here. That is normal, but when tracing build issues, note that the visible source is not named `88pm8607-regulator.c`.
- Study notes: useful for verifying whether a file is standalone or split across multiple objects. In this subset, all highlighted regulator drivers build as single objects.

## `sources/bpf-next/drivers/regulator/aat2870-regulator.c`
- Purpose: platform regulator driver for four AAT2870 LDOs, using the parent MFD’s register read/update callbacks instead of regmap.
- Important symbols: `struct aat2870_regulator`, LDO ops, shared voltage table `aat2870_ldo_voltages`, descriptor macro `AAT2870_LDO`, helper `aat2870_get_regulator()`, and probe `aat2870_regulator_probe()`.
- Dependencies: `mfd/aat2870.h`, parent `struct aat2870_data` methods `read` and `update`, regulator core, and platform data for init constraints.
- Integration role: each platform device instance corresponds to one regulator ID; the driver derives enable/vsel register fields from `pdev->id` and registers the matching descriptor.
- Risks: `aat2870_get_regulator()` mutates static shared descriptor/state objects on each probe, which is safe only if instances are homogeneous and not probed concurrently in conflicting ways. Bitfield selection logic is compact but easy to get wrong when extending to new IDs.
- Study notes: this is a good example of an older per-instance platform regulator driver without regmap abstraction.

## `sources/bpf-next/drivers/regulator/ab8500-ext.c`
- Purpose: driver for AB8500 external fixed regulators `VEXTSUPPLY1..3`, including SW/HW control mode handling and fixed-voltage validation.
- Important symbols: `struct ab8500_ext_regulator_info`, per-regulator `ab8500_ext_regulator_info[]`, fixed constraints in `ab8500_ext_regulators[]`, ops implementing enable/disable/is_enabled/mode/set_voltage/list_voltage`, and probe `ab8500_ext_regulator_probe()`.
- Dependencies: AB8500/ABX500 MFD APIs such as `abx500_mask_and_set_register_interruptible()` and `abx500_get_register_interruptible()`, OF matching, regulator framework constraints, and AB8500 revision helpers.
- Integration role: registers all three external supplies from one platform device and translates regulator framework operations into shared PMIC control-register writes.
- Risks: like several older drivers here, it mutates global static regulator descriptors/state during probe, including a revision-specific inversion fix for `VEXTSUPPLY3` on AB8500 2.x. `set_voltage` only accepts exactly the constrained fixed voltage, so misconfigured board constraints fail hard.
- Study notes: the distinction among `update_val`, `update_val_hp`, `update_val_lp`, and `update_val_hw` is the main behavior to understand; this file is more about mode/control semantics than voltage programming.
