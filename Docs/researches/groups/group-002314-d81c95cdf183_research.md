## `sources/bpf-next/drivers/mmc/core/mmc.c`
- Purpose: core MMC/eMMC card bring-up, EXT_CSD/CSD/CID decoding, timing/bus-width/signal-voltage selection, sysfs attribute export, suspend/resume/shutdown, cache/CMDQ/HPI enablement, and bus-ops wiring.
- Important symbols/configuration: `mmc_init_card()` is the central init state machine; `mmc_decode_cid()`, `mmc_decode_csd()`, `mmc_decode_ext_csd()` populate `struct mmc_card`; `mmc_select_timing()` chooses HS/HS200/HS400/HS400ES; `mmc_select_bus_width()`, `mmc_select_powerclass()`, `mmc_set_bus_speed()` finish interface setup; `mmc_ops` binds detect/suspend/resume/reset/cache/undervoltage callbacks; sysfs is built from `MMC_DEV_ATTR(...)` plus `mmc_std_attrs`.
- Dependencies: relies heavily on `mmc_ops.c` helpers (`mmc_switch`, `mmc_get_ext_csd`, `mmc_send_*`, tuning/bus-test helpers), host controller callbacks in `host->ops`, quirks from `mmc_fixup_device()`, DT property `broken-hpi`, runtime PM, and power-sequence/reset helpers.
- Integration role: this is the MMC core’s policy layer between low-level command helpers and higher block/driver layers. `mmc_attach_mmc()` probes the device and publishes the card after successful init.
- Risks: revision-specific EXT_CSD handling is dense and easy to regress; multiple fallback paths treat `-EBADMSG` specially; bus-width validation may depend on either bus-test commands or EXT_CSD rereads; date correction logic is revision-sensitive; cache/CMDQ/HPI enabling changes persistent card state and must match host capability.
- Study notes: read `mmc_init_card()` top-to-bottom first, then map each helper it calls; the most important subflows are “decode registers”, “select timing”, and “power-management/shutdown”.

## `sources/bpf-next/drivers/mmc/core/mmc_ops.c`
- Purpose: low-level MMC command helpers for status polling, idle/op-cond negotiation, CSD/CID/EXT_CSD transfers, busy handling, CMD6 switching, tuning, bus testing, BKOPS, sanitize, HPI, and CMDQ mode switching.
- Important symbols/configuration: `mmc_send_op_cond()` and `__mmc_send_op_cond_cb()` implement CMD1 polling; `__mmc_switch()` is the core EXT_CSD write path; `mmc_prepare_busy_cmd()`, `__mmc_poll_for_busy()`, `mmc_switch_status()` abstract busy completion; `tuning_blk_pattern_4bit/8bit` drive HS200 tuning validation; `mmc_run_bkops()`, `mmc_sanitize()`, `mmc_cmdq_enable()/disable()` expose higher-level maintenance features.
- Dependencies: uses `mmc_wait_for_cmd()`, `mmc_wait_for_req()`, `mmc_retune_hold/release()`, host `card_busy()` capability, host SPI/native mode differences, and card feature flags filled by `mmc.c`.
- Integration role: command/transport layer used by `mmc.c`, block paths, and test code. It centralizes card-state polling and timeout semantics so higher layers do not reimplement command details.
- Risks: SPI vs native response handling diverges in many paths; `__mmc_switch()` timing transitions are subtle and can temporarily change host timing before status verification; polling fallback behavior depends on host busy-detect support; temporary buffers are allocated for EXT_CSD/tuning/CXD reads.
- Study notes: `__mmc_switch()` and `mmc_send_op_cond()` are the two core control paths; `mmc_busy_cb()` explains how different “busy command” classes are interpreted.

## `sources/bpf-next/drivers/mmc/core/mmc_ops.h`
- Purpose: shared declarations for MMC command helpers plus the inline bitfield extractor used when decoding CSD/CID responses.
- Important symbols/configuration: `enum mmc_busy_cmd` classifies busy-state polling context; prototypes expose selection, switch, status, EXT_CSD, tuning, BKOPS, sanitize, and CMDQ helpers; `unstuff_bits()` extracts packed response fields from 128-bit register words.
- Dependencies: consumed by `mmc.c`, `mmc_ops.c`, `mmc_test.c`, and likely other core files through `struct mmc_host/card/command`.
- Integration role: narrow interface boundary between MMC policy code and transport helpers.
- Risks: `unstuff_bits()` is bit-layout sensitive and assumes the response word ordering used by the core; misuse of `enum mmc_busy_cmd` would change polling/error semantics.
- Study notes: treat `unstuff_bits()` as foundational for register decoding in `mmc.c`.

## `sources/bpf-next/drivers/mmc/core/mmc_test.c`
- Purpose: debug/test driver for functional, stress, scatter-gather, timing, reset, and performance validation of MMC/SD cards via debugfs.
- Important symbols/configuration: debugfs files `test` and `testlist`; `mmc_test_cases[]` is the test catalog; `mmc_test_run()` drives prepare/run/cleanup; `mmc_test_area_*()` manages large-transfer test regions; `mmc_test_nonblock_transfer()` exercises async pre_req/post_req flows; `mmc_test_ongoing_transfer()` probes “commands during transfer”; `RESULT_*` encodes outcome classes.
- Dependencies: uses core/block helpers such as `mmc_set_blocklen`, `mmc_wait_for_req`, `mmc_erase`, `mmc_hw_reset`, `mmc_cmdq_disable/enable`, host caps/limits, debugfs, seq_file, and optional `CONFIG_HIGHMEM`.
- Integration role: standalone validation client of the MMC core, useful for host-driver bring-up and regression testing. It temporarily claims cards for testing and records per-card results in global lists.
- Risks: tests overwrite/erase card regions and are destructive within chosen areas; many tests depend on host limit fields being correct; async request testing assumes coherent `pre_req`/`post_req` support; long performance loops can run for tens of seconds; global result/debugfs lists are shared across cards and protected by a single mutex.
- Study notes: start at `mmc_test_cases[]`, then `mtf_test_write()` and `mmc_test_run()`; for performance logic, follow `mmc_test_area_init()` and `mmc_test_area_io_seq()`.

## `sources/bpf-next/drivers/mmc/core/pwrseq.c`
- Purpose: registry and dispatch layer for MMC power-sequence providers referenced from device tree.
- Important symbols/configuration: global `pwrseq_list` with `pwrseq_list_mutex`; `mmc_pwrseq_alloc()` resolves `mmc-pwrseq` phandle and grabs a module ref; `mmc_pwrseq_pre_power_on()`, `post_power_on()`, `power_off()`, `reset()` forward to provider ops; `mmc_pwrseq_register()/unregister()` manage provider membership.
- Dependencies: device tree (`of_parse_phandle`, `device_match_of_node`), module refcounting, and `struct mmc_pwrseq` defined in `pwrseq.h`.
- Integration role: decouples generic host/card logic from board- or device-specific power/reset sequencing implementations.
- Risks: hosts get `-EPROBE_DEFER` until the matching provider registers; only a DT-backed lookup path is present here.
- Study notes: this file is the small dispatcher; the real sequencing behavior lives in provider drivers.

## `sources/bpf-next/drivers/mmc/core/pwrseq.h`
- Purpose: public interface for MMC power-sequence providers and host-side consumers.
- Important symbols/configuration: `struct mmc_pwrseq_ops` defines `pre_power_on`, `post_power_on`, `power_off`, `reset`; `struct mmc_pwrseq` carries ops, owning device, list linkage, and module owner; `CONFIG_OF` gates real APIs versus stubs.
- Dependencies: included by the registry and provider implementations.
- Integration role: ABI-like header for pluggable power-sequence modules.
- Risks: non-OF builds silently reduce most functions to no-ops or `-ENOSYS`, so callers must tolerate absent sequencing.
- Study notes: useful to read before any provider file; it defines the only supported hooks.

## `sources/bpf-next/drivers/mmc/core/pwrseq_emmc.c`
- Purpose: simple eMMC hardware reset power-sequence provider.
- Important symbols/configuration: `struct mmc_pwrseq_emmc` wraps a `reset_gpio` and restart notifier; `mmc_pwrseq_emmc_reset()` toggles reset with `1us` assert and `200us` recovery; `mmc_pwrseq_emmc_reset_nb()` repeats that path during restart; DT match is `"mmc-pwrseq-emmc"`.
- Dependencies: generic pwrseq registry, GPIO consumer API, platform driver core, restart notifier API.
- Integration role: provides `reset()` for hosts/cards that need dedicated eMMC reset signalling, including emergency reboot coverage when GPIO access is atomic-safe.
- Risks: emergency reboot support is disabled for sleepy GPIO controllers; reset timing is fixed in code; provider only exposes reset, not power-on/power-off sequencing.
- Study notes: probe path is short; the key design choice is conditional registration of a high-priority restart handler.

## `sources/bpf-next/drivers/mmc/core/pwrseq_sd8787.c`
- Purpose: power-sequence provider for Marvell SD8787 and Microchip WILC1000-style devices with distinct GPIO sequencing.
- Important symbols/configuration: `struct mmc_pwrseq_sd8787` holds `reset_gpio` and `pwrdn_gpio`; `mmc_pwrseq_sd8787_pre_power_on()/power_off()` implement the SD8787 sequence; `mmc_pwrseq_wilc1000_pre_power_on()/power_off()` implement an alternate sequence selected through OF match `.data`; compatibles are `"mmc-pwrseq-sd8787"` and `"mmc-pwrseq-wilc1000"`.
- Dependencies: pwrseq registry, GPIO consumer API, OF match data, platform driver core.
- Integration role: board/device-specific glue for SDIO-attached combo chips that need more than a generic reset pulse.
- Risks: fixed sleeps (`300ms`, `5ms`) are hard-coded; semantics of GPIO names change for WILC1000 (`powerdown` used as `CHIP_EN`), so bindings must match expectations exactly.
- Study notes: match data selects ops, so one driver serves two sequencing variants.

## `sources/bpf-next/drivers/mmc/core/pwrseq_simple.c`
- Purpose: generic power-sequence provider with optional external clock, reset-controller support, reset GPIO arrays, and configurable delays.
- Important symbols/configuration: `struct mmc_pwrseq_simple`; properties `post-power-on-delay-ms` and `power-off-delay-us`; optional `ext_clock`; optional shared reset control if exactly one `reset-gpios` phandle is present, otherwise GPIO-array fallback; `mmc_pwrseq_simple_pre_power_on()`, `post_power_on()`, `power_off()` implement the sequence.
- Dependencies: pwrseq registry, clocks, reset framework, GPIO arrays, firmware properties/OF.
- Integration role: default reusable provider for common “assert reset, enable clock, deassert reset, delay” board designs.
- Risks: `mmc_pwrseq_simple_set_gpios_value()` allocates a bitmap on each transition and silently does nothing on allocation failure; behavior changes depending on whether reset is modeled as reset-controller or GPIOs; delay properties are optional and unvalidated beyond type.
- Study notes: probe logic is mostly resource discovery; sequencing itself is compact and easy to trace.

## `sources/bpf-next/drivers/mmc/core/queue.c`
- Purpose: block-mq queue implementation for MMC block devices, including CQE/HSQ dispatch, timeout handling, recovery, scatterlist allocation, and queue-limit setup.
- Important symbols/configuration: `mmc_issue_type()` classifies requests into sync/DCMD/async; `mmc_mq_queue_rq()` is the submission hot path; `mmc_cqe_timed_out()` and `mmc_mq_recovery_handler()` handle CQE errors/recovery; `mmc_alloc_disk()` derives `queue_limits` from card/host capabilities; `mmc_init_queue()` sets queue depth (`cmdq_depth` for CQE, otherwise `MMC_QUEUE_DEPTH`); discard support comes from `mmc_queue_setup_discard()`.
- Dependencies: block layer (`blk_mq_*`), MMC block-layer helpers such as `mmc_blk_mq_issue_rq`, `mmc_blk_cqe_recovery`, `mmc_blk_mq_complete`, DMA merge-boundary helpers, host CQE ops, card feature fields from `mmc.c`.
- Integration role: bridge from generic block requests to MMC request execution, enforcing host/card capability limits and coordinating recovery with the core.
- Risks: concurrency is delicate around `mq->busy`, `in_flight[]`, and `recovery_needed`; timeout behavior differs sharply between CQE and non-CQE paths; queue depth must match hardware for CQE tags; request/card reference accounting depends on correct started/not-started transitions.
- Study notes: trace `mmc_init_queue()` setup first, then `mmc_mq_queue_rq()` and `mmc_mq_recovery_handler()` for runtime behavior.

## `sources/bpf-next/drivers/mmc/core/queue.h`
- Purpose: type definitions and inline helpers for the MMC block-mq layer.
- Important symbols/configuration: enums `mmc_issued`, `mmc_issue_type`, and `mmc_drv_op`; `struct mmc_blk_request` is the embedded command/data bundle; `struct mmc_queue_req` adds SG state and driver-op metadata; `struct mmc_queue` tracks in-flight counts, CQE busy flags, recovery state, work items, and blk-mq tag set; inline helpers convert between `request` and `mmc_queue_req`.
- Dependencies: block layer types, `struct mmc_host/card`, and block-path code in `queue.c`/`block.c`.
- Integration role: shared data model for queue submission, completion, driver-specific ioctls, and recovery.
- Risks: `in_flight[]`/`cqe_busy` correctness relies on external locking discipline; `MMC_ISSUE_*` categorization directly affects timeout/recovery behavior.
- Study notes: `mmc_tot_in_flight()` and `mmc_cqe_qcnt()` are small but important for request lifetime and retune decisions.

## `sources/bpf-next/drivers/mmc/core/quirks.h`
- Purpose: static quirk/fixup tables and matcher logic for known SD/MMC/SDIO device bugs and vendor-specific behavior.
- Important symbols/configuration: tables `mmc_sd_fixups`, `mmc_blk_fixups`, `mmc_ext_csd_fixups`, `sdio_fixup_methods`, `sdio_card_init_methods`; examples include broken cache flush/poweroff notify, broken trim/secure erase, no CMD23, long read timeout, broken HPI, broken MDT; `mmc_fixup_device()` matches on manfid/oemid/name/CIS/ext_csd rev/revision range/OF compatible/date and calls the table’s fixup function.
- Dependencies: fixup macros and helpers from `card.h`, OF compatibility matching, CID/EXT_CSD fields populated during card decode.
- Integration role: policy override layer that patches capability/quirk bits after identification and before normal operation relies on them.
- Risks: matching is order-sensitive and depends on accurate decoded CID dates/revisions; overly broad entries can disable features on unaffected devices; quirks materially change erase, trim, tuning, cache, and poweroff behavior.
- Study notes: `mmc.c` explicitly runs `mmc_fixup_device(card, mmc_ext_csd_fixups)` after EXT_CSD revision is known; read the matcher at the bottom after skimming the tables.

## `sources/bpf-next/drivers/mmc/core/regulator.c`
- Purpose: regulator helpers for VMMC/VQMMC/VQMMC2, OCR mask derivation, signal-voltage switching, and undervoltage event handling.
- Important symbols/configuration: under `CONFIG_REGULATOR`, `mmc_regulator_get_ocrmask()` derives supported OCR bits from regulator voltages; `mmc_regulator_set_ocr()` powers VMMC to the selected OCR bit; `mmc_regulator_set_vqmmc()` and `mmc_regulator_set_vqmmc2()` perform signal-voltage transitions; `mmc_regulator_get_supply()` acquires optional regulators; `mmc_regulator_register_undervoltage_notifier()` wires regulator events to `uv_work`, whose worker calls `mmc_handle_undervoltage(host)`.
- Dependencies: regulator framework, MMC host `ios` state, workqueues, notifier API, core voltage helpers such as `mmc_vddrange_to_ocrmask()`.
- Integration role: shared power-supply glue for host drivers and graceful undervoltage shutdown support used by the MMC core.
- Risks: optional regulators are represented by `ERR_PTR` and callers must distinguish “absent” from “probe defer”; `mmc_regulator_set_voltage_if_supported()` may return positive `1` to mean “already set”; undervoltage handling sets `host->undervoltage` and queues one high-priority worker, so reset/clear semantics must happen elsewhere.
- Study notes: the two main paths are “probe-time supply discovery” and “runtime voltage change / undervoltage notification”.
