## `sources/bpf-next/drivers/firmware/arm_scpi.c`
- Purpose: ARM SCPI transport/command driver over mailbox/shared memory, exposing clocks, DVFS, sensors, and device power-state services to the kernel through `struct scpi_ops`.
- Important symbols: `struct scpi_xfer`, `struct scpi_chan`, `struct scpi_drvinfo`, `scpi_send_message()`, `scpi_process_cmd()`, `scpi_probe()`, plus dual command maps (`scpi_std_commands` vs `scpi_legacy_commands`) and packed shared-memory layouts for standard vs legacy firmware.
- Dependencies/integration: depends on mailbox, DT `mboxes`/`shmem`, PM OPP, and `linux/scpi_protocol.h`; registers as `arm,scpi` / `arm,scpi-pre-1.0`, exports `get_scpi_ops()`, publishes sysfs version attributes, and populates child OF devices.
- Risks/study notes: singleton global `scpi_info` means one active SCPI instance and global mutation of `scpi_ops` for legacy mode; legacy RX matching is FIFO/head-based because replies lack command IDs; fixed `MAX_SCPI_XFERS` and 30 ms timeout can throttle or drop under load; little-endian conversion is mandatory across all SCP-shared buffers.

## `sources/bpf-next/drivers/firmware/arm_sdei.c`
- Purpose: firmware-facing implementation of ARM SDEI, managing shared and per-CPU delegated exception events via SMCCC `SMC`/`HVC` calls.
- Important symbols: global conduit hook `sdei_firmware_call`, event container `struct sdei_event`, list/lock pair `sdei_events_lock` + `sdei_list_lock`, event lifecycle APIs (`sdei_event_register/enable/disable/unregister()`), and platform lifecycle hooks (`sdei_cpuhp_*`, PM notifier, reboot notifier).
- Dependencies/integration: uses ARM SMCCC, CPU hotplug, CPU PM, reboot notifier, ACPI/DT discovery, and GHES integration; probe chooses conduit from DT `method` or ACPI PSCI behavior; exports GHES helpers and event APIs used by architecture/error-handling code.
- Risks/study notes: global interface state is intentionally torn down by `sdei_mark_interface_broken()`, after which calls silently map to `-EIO`; lock ordering is explicit and important (mutex before spinlock); private events are re-registered through CPU cross-calls, so CPU online/offline and NMI context restrictions materially affect correctness.

## `sources/bpf-next/drivers/firmware/broadcom/Kconfig`
- Purpose: Kconfig entry points for Broadcom firmware helpers: NVRAM parsing, SPROM fallback population, and BNXT OP-TEE firmware management.
- Important configuration: `BCM47XX_NVRAM` is the base parser, `BCM47XX_SPROM` depends on it and selects `GENERIC_NET_UTILS`, and `TEE_BNXT_FW` is a tristate gated by Broadcom iProc + OP-TEE or `COMPILE_TEST`.
- Dependencies/integration: the file establishes the build/runtime feature graph for `bcm47xx_nvram.c`, `bcm47xx_sprom.c`, and `tee_bnxt_fw.c`.
- Risks/study notes: `BCM47XX_SPROM` is unusable without `BCM47XX_NVRAM`; `TEE_BNXT_FW` defaulting on `ARCH_BCM_IPROC` makes secure-firmware support opt-out on that platform.

## `sources/bpf-next/drivers/firmware/broadcom/Makefile`
- Purpose: object wiring for the Broadcom firmware directory.
- Important configuration: builds `bcm47xx_nvram.o`, `bcm47xx_sprom.o`, and `tee_bnxt_fw.o` behind `CONFIG_BCM47XX_NVRAM`, `CONFIG_BCM47XX_SPROM`, and `CONFIG_TEE_BNXT_FW`.
- Integration role: this is the direct build link between the Kconfig symbols and the implementation files.

## `sources/bpf-next/drivers/firmware/broadcom/bcm47xx_nvram.c`
- Purpose: early and late access layer for Broadcom router flash NVRAM, exposing key/value lookup, GPIO alias lookup, and raw-content export.
- Important symbols: `struct nvram_header`, global buffer/state `nvram_buf` and `nvram_len`, discovery path `bcm47xx_nvram_find_and_copy()`, initializers `bcm47xx_nvram_init_from_iomem()` / `bcm47xx_nvram_init_from_mem()`, and exported readers `bcm47xx_nvram_getenv()`, `bcm47xx_nvram_gpio_pin()`, `bcm47xx_nvram_get_contents()`.
- Dependencies/integration: uses raw I/O mapping for early boot and optionally MTD partition `"nvram"` later; other Broadcom code, especially SPROM fallback logic, consumes the exported APIs.
- Risks/study notes: this is a global singleton with no locking or reset path; validity checks rely on magic and length but not CRC; flash scanning is heuristic (end-of-flash sizes plus 4 KB/1 KB fallbacks); copies are truncated to `NVRAM_SPACE`, so oversized images are partially preserved with warning only.

## `sources/bpf-next/drivers/firmware/broadcom/bcm47xx_sprom.c`
- Purpose: synthesizes `struct ssb_sprom`/board data from Broadcom NVRAM when hardware SPROM is absent or inaccessible.
- Important symbols: parser helpers `create_key()`, `get_nvram_var()`, `nvram_read_*()` generators, the large revision-mask mapper `bcm47xx_sprom_fill_auto()`, bus-specific fillers `bcm47xx_get_sprom_ssb()` and `bcm47xx_get_sprom_bcma()`, and early registrar `bcm47xx_sprom_register_fallbacks()`.
- Dependencies/integration: depends on exported NVRAM access, SSB and BCMA APIs, MAC helpers, and built-in bus support; registers fallback callbacks at `fs_initcall()` so bus drivers can request SPROM very early.
- Risks/study notes: the NVRAM-to-SPROM mapping table is large and manual, so revision-mask mistakes are easy to introduce; `mac_addr_used` is global mutable state for synthesized MACs; many parse failures degrade to warnings/partial data; BCMA prefix aliasing only searches `devpath0..2`.

## `sources/bpf-next/drivers/firmware/broadcom/tee_bnxt_fw.c`
- Purpose: OP-TEE client driver and exported API for secure BNXT firmware boot and coredump extraction.
- Important symbols: global `struct tee_bnxt_fw_private pvt_data`, TA command IDs `TA_CMD_BNXT_FASTBOOT` / `TA_CMD_BNXT_COPY_COREDUMP`, argument builder `prepare_args()`, exported entry points `tee_bnxt_fw_load()` and `tee_bnxt_copy_coredump()`, and TEE client probe/remove/shutdown hooks.
- Dependencies/integration: binds to a TEE client device UUID, opens a session to the trusted application, allocates a 4 MiB shared-memory buffer, and exposes helper APIs for other BNXT-side code.
- Risks/study notes: implementation assumes a single global device/session; TA failures are largely collapsed to `-EINVAL`; coredump transfer loops over the shared-memory window and repeatedly maps VA from the SHM object; remove and shutdown duplicate cleanup logic.

## `sources/bpf-next/drivers/firmware/cirrus/Kconfig`
- Purpose: configuration surface for the Cirrus `cs_dsp` core and its KUnit support.
- Important configuration: hidden core symbol `FW_CS_DSP`, helper module `FW_CS_DSP_KUNIT_TEST_UTILS`, and `FW_CS_DSP_KUNIT_TEST` which depends on `KUNIT`, `REGMAP`, and `FW_CS_DSP`, defaults with `KUNIT_ALL_TESTS`, and selects the utils module.
- Dependencies/integration: this file controls whether the reusable DSP loader and its dedicated tests are built.
- Risks/study notes: `FW_CS_DSP` itself is non-user-facing here, implying it is selected elsewhere; test utilities can be built independently of the full KUnit test bundle.

## `sources/bpf-next/drivers/firmware/cirrus/Makefile`
- Purpose: build glue for the Cirrus DSP core and test subtree.
- Important configuration: `cs_dsp.o` is gated by `CONFIG_FW_CS_DSP`; `obj-y += test/` always descends into the test directory, with actual objects still gated inside that sub-Makefile.
- Integration role: keeps test infrastructure colocated with the driver while preserving config-based object selection.

## `sources/bpf-next/drivers/firmware/cirrus/cs_dsp.c`
- Purpose: main Cirrus DSP firmware runtime: parses WMFW/WMDR binaries, maps DSP memory regions, creates coefficient controls, manages power/run/stop lifecycles, and handles bus error/watchdog/debug flows for ADSP1, ADSP2, and HALO.
- Important symbols: per-core vtables in `struct cs_dsp_ops`; memory mapping helpers `cs_dsp_region_to_reg()` / `cs_dsp_halo_region_to_reg()`; firmware loaders `cs_dsp_load()` and `cs_dsp_load_coeff()`; control APIs `cs_dsp_coeff_*`; lifecycle APIs `cs_dsp_*_init()`, `cs_dsp_power_up()`, `cs_dsp_run()`, `cs_dsp_stop()`, `cs_dsp_power_down()`; parser/building helpers for algorithms, controls, packed data chunks, and write sequences.
- Dependencies/integration: built on regmap, firmware blobs (`wmfw.h`), debugfs, client callback hooks, and optional KUnit stubs; exported in namespace `FW_CS_DSP` for codec/firmware clients to initialize DSP instances and interact with controls.
- Risks/study notes: binary parsing is dense and endian/overflow sensitive, especially old/new WMFW and coefficient formats; control behavior depends on subtle flag combinations (`VOLATILE`, `READABLE`, `WRITEABLE`, `SYS`); HALO packed/unpacked memory aliasing and ADSP revision-specific ops are central to address math; write-sequence and acked-control paths are ABI-relevant because they encode/decode firmware-defined binary protocols.

## `sources/bpf-next/drivers/firmware/cirrus/cs_dsp.h`
- Purpose: private local header for `cs_dsp.c`.
- Important symbols: only exposes `cs_dsp_can_emit_message()` when `CONFIG_KUNIT` is enabled.
- Dependencies/integration: used to share the KUnit-visible logging gate without widening the public API surface.
- Risks/study notes: intentionally minimal; the forward-dated 2026 copyright stands out but has no code effect.

## `sources/bpf-next/drivers/firmware/cirrus/test/Makefile`
- Purpose: composes the Cirrus DSP KUnit support and test modules.
- Important configuration: `cs_dsp_test_utils` aggregates mock builders/regmaps/helpers; `cs_dsp_test` aggregates the actual KUnit suites; each target is gated by its own config symbol.
- Integration role: keeps reusable test utilities separate from the test suite, matching the Kconfig split.

## `sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_mock_bin.c`
- Purpose: builds synthetic coefficient (`WMDR`) firmware blobs for KUnit tests and wraps them as `struct firmware`.
- Important symbols: `struct cs_dsp_mock_bin_builder`, `cs_dsp_mock_bin_init()`, `cs_dsp_mock_bin_get_firmware()`, `cs_dsp_mock_bin_add_raw_block()`, and convenience helpers for info/name/patch/off32 blocks.
- Dependencies/integration: depends on KUnit allocators, firmware structs from `wmfw.h`, and test-private `struct cs_dsp_test`; feeds `cs_dsp_load_coeff()` test paths.
- Risks/study notes: uses GNU-style `void *` pointer arithmetic; helper assertions abort tests rather than returning recoverable errors; `cs_dsp_mock_bin_add_name_or_info()` ignores its `type` parameter and always emits `WMFW_INFO_TEXT`, so tests relying on true `WMFW_NAME_TEXT` behavior would be masked.

## `sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_mock_mem_maps.c`
- Purpose: provides canned DSP memory-region layouts plus helpers for addressing, sizing, packed/unpacked conversions, and synthetic XM algorithm-header generation.
- Important symbols: exported region tables like `cs_dsp_mock_halo_dsp1_regions`, size helpers such as `cs_dsp_mock_size_of_region()`, address helpers like `cs_dsp_mock_base_addr_for_mem()`, and XM-header builders/writers including `cs_dsp_create_mock_xm_header()` and `cs_dsp_mock_xm_header_write_to_regmap()`.
- Dependencies/integration: shared by KUnit suites and other mock helpers to model ADSP2/HALO memory maps and firmware headers without hardware.
- Risks/study notes: several helpers identify the active memory-map family by pointer equality on `dsp->mem`, so copied arrays would break size lookup; most failures are hard KUnit assertions, making these helpers strict fixtures rather than defensive libraries.

## `sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_mock_regmap.c`
- Purpose: constructs cache-only mock regmaps for ADSP2 and HALO tests, with valid register ranges and defaults matching the driver’s expectations.
- Important symbols: fake `regmap_bus` callbacks that fail on real bus access, per-platform `regmap_config` tables, drop helpers (`cs_dsp_mock_regmap_drop_*()`), dirtiness checker `cs_dsp_mock_regmap_is_dirty()`, and initializer `cs_dsp_mock_regmap_init()`.
- Dependencies/integration: used by KUnit suites to validate register writes through regcache rather than hardware I/O.
- Risks/study notes: any unexpected cache miss or sync turns into a failing bus callback, which is intentional but brittle if driver behavior changes; register defaults/ranges must track `cs_dsp.c` register definitions closely or tests will diverge from implementation reality.

## `sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_mock_utils.c`
- Purpose: tiny utility module shell for the test helper namespace.
- Important symbols: only module metadata plus `MODULE_IMPORT_NS("FW_CS_DSP")`.
- Dependencies/integration: ensures the test utility module can consume symbols exported from the main `cs_dsp` namespace.

## `sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_mock_wmfw.c`
- Purpose: builds synthetic WMFW firmware images, including data blocks and algorithm/control metadata, for parser and loader tests.
- Important symbols: `struct cs_dsp_mock_wmfw_builder`, `cs_dsp_mock_wmfw_init()`, `cs_dsp_mock_wmfw_get_firmware()`, raw/info/data block helpers, and the algorithm-info block state machine `start_alg_info_block()` / `add_coeff_desc()` / `end_alg_info_block()`.
- Dependencies/integration: depends on KUnit, `wmfw.h` layout structs, and mock region-size helpers; drives `cs_dsp_load()` test coverage across ADSP2/HALO and multiple format versions.
- Risks/study notes: heavy format-version branching mirrors real parser complexity and can hide mismatches if the builders are wrong in the same way as the parser; builders assert on misuse instead of returning errors; default format version selection is DSP-type-dependent (`2` for ADSP2, `3` otherwise).
