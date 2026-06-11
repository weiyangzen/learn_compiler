## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

**Purpose:** Partial ABI XML fixture for libabigail suppression/diff tests. This chunk records 64-bit C ABI metadata (`abi-instr`, `class-decl`, `enum-decl`, `function-decl`, `var-decl`, `function-type`) for Linux kernel subsystems, mainly device-mapper, EDAC, OPP, cpufreq/cpuidle, LEDs, and the start of ARM SCPI firmware.

**Important symbols/configuration:**
- Device-mapper ABI: `dm_per_bio_data`, `dm_get_table_device`, `dm_table_*`, `dm_register_target`, `dm_io`, `dm_kcopyd_*`, `dm_bufio_*`, snapshot/exception-store APIs.
- EDAC ABI: `mem_ctl_info`, `csrow_info`, `dimm_info`, enums such as `mem_type`, `edac_type`, `hw_event_mc_err_type`, and exported handlers/allocation functions like `edac_mc_alloc`, `edac_mc_handle_error`, `edac_device_*`, `edac_pci_*`.
- OPP ABI: `dev_pm_opp`, `opp_table`, `dev_pm_opp_supply`, `dev_pm_set_opp_data`, and many `dev_pm_opp_*` exported functions for lookup, add/remove, regulators, clock names, genpd attachment, notifier registration, and OF parsing.
- cpufreq/cpuidle ABI: `cpufreq_driver`, `cpufreq_freqs`, `freq_attr`, governor structures, exported functions for policy, transition, notifier, driver, governor, frequency-table, and cpuidle driver/device registration.
- LEDs ABI: `led_init_data`, globals `leds_list_lock`, `leds_list`, `led_colors`, and exported LED class/trigger/core functions.
- ABI identity is carried through `type-id-*`, byte/bit sizes, member layout offsets, source filepath/line metadata, symbol names, and function signatures.

**Dependencies:** The XML references kernel headers and implementation paths such as `include/linux/device-mapper.h`, `include/linux/dm-io.h`, `include/linux/edac.h`, `include/linux/pm_opp.h`, `include/linux/cpufreq.h`, `include/linux/leds.h`, plus implementation files under `drivers/md`, `drivers/edac`, `drivers/opp`, `drivers/cpufreq`, `drivers/cpuidle`, `drivers/leds`, and `drivers/firmware`.

**Integration role:** This file is test data, not executable code. Libabigail likely consumes it as an ABI corpus input to validate ABI comparison and suppression behavior. The chunk’s value is in stable structural/signature metadata: offsets, sizes, symbol bindings, enum values, and type graph references.

**Risks:**
- The chunk begins and ends mid-XML, so local well-formedness cannot be assessed from this view.
- Type IDs are cross-referenced across the larger file; many referenced definitions are outside the chunk.
- Small changes to layout offsets, enum values, function signatures, or symbol visibility would be semantically meaningful for ABI diff tests.
- Because this is fixture data, hand-editing without regenerating from the intended ABI source could desynchronize expected test behavior.

**Study notes:** Read this as an ABI snapshot rather than source logic. Track each `abi-instr path` as a translation-unit boundary, then follow `type-id` links to connect structures, pointer typedefs, callbacks, and exported functions. Pay special attention to callback-heavy structs such as `dm_exception_store_type`, `cpufreq_driver`, and `opp_table`, since they encode ABI contracts through function pointer fields.
