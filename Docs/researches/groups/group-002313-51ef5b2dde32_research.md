## `sources/bpf-next/drivers/misc/xilinx_sdfec.c`
- Purpose: platform/misc driver for Xilinx SD-FEC16; exposes a misc char device with `ioctl()` and `poll()` so userspace can configure FEC mode, LDPC tables, IRQs, turbo settings, and read status/stats.
- Important symbols: large register map macros; `struct xsdfec_dev` holds MMIO base, clocks, config cache, IRQ/stat state, and poll waitqueue; `xsdfec_dev_ioctl()` is the control hub; `xsdfec_irq_thread()` converts ISR/ECC bits into driver state transitions like `XSDFEC_NEEDS_RESET` and `XSDFEC_PL_RECONFIGURE`.
- Dependencies/config: depends on DT properties such as `xlnx,sdfec-code`, stream width/word settings, optional IRQ, and named clocks; uses `uapi/misc/xilinx_sdfec.h` ABI, miscdevice, clock framework, `pin_user_pages_fast()`, and threaded IRQ APIs.
- Integration role: probe enables clocks, maps registers, parses DT, registers IRQ and miscdevice, then syncs software config with hardware; userspace can push LDPC register/table programming via `XSDFEC_ADD_LDPC_CODE_PARAMS` before starting the engine.
- Risks/study notes: heavy userspace-driven MMIO programming means correctness depends on register/value validation paths like `xsdfec_reg[0-3]_write()` and `xsdfec_table_write()`; only error/stat flags are spinlocked, so config/start-stop paths rely on simple state checks rather than broader serialization; good entry points to study are `xsdfec_add_ldpc()`, `xsdfec_irq_thread()`, and `xsdfec_probe()`.

## `sources/bpf-next/drivers/misc/xilinx_tmr_inject.c`
- Purpose: simple platform driver for Xilinx TMR Inject IP, intended to trigger MicroBlaze/TMR fault injection from software.
- Important symbols: `struct xtmr_inject_dev`, MMIO accessors, `xtmr_inject_init()` for programming control/address/instruction injection registers, and `xtmr_inject_set()` which calls `xmb_inject_err()` when debugfs receives `1`.
- Dependencies/config: requires DT `compatible = "xlnx,tmr-inject-1.0"` and `xlnx,magic`; uses `asm/xilinx_mb_manager.h`, fault-injection helpers, module param `inject_request`, and debugfs.
- Integration role: probe maps MMIO, validates the magic value, initializes hardware, then creates a global debugfs tree `xtmr_inject/inject_fault/...` used to trigger injections.
- Risks/study notes: `dbgfs_root` is global rather than per-device, so multiple instances would contend; remove only tears down debugfs and does not actively disable hardware state; study `xtmr_inject_init()` and the debugfs plumbing first.

## `sources/bpf-next/drivers/misc/xilinx_tmr_manager.c`
- Purpose: platform driver for Xilinx TMR Manager IP, configuring recovery/break behavior and registering error/reset callbacks with MicroBlaze manager support.
- Important symbols: `struct xtmr_manager_dev`, `xtmr_manager_init()`, sysfs attributes `errcnt` and `dis_block_break`, plus callbacks `xmb_manager_update_errcnt()` and `xmb_manager_reset_handler()`.
- Dependencies/config: requires DT `compatible = "xlnx,tmr-manager-1.0"` and `xlnx,magic1`; uses `asm/xilinx_mb_manager.h` for `xmb_manager_register()`.
- Integration role: on probe it maps MMIO, stores physical base, programs SEMIMR/CR/BDIR, then registers callback metadata so external break-handling code can block break, clear faults, and increment stats.
- Risks/study notes: there is no visible remove/unregister path for the external registration; `err_cnt` is a plain counter with no locking; `dis_block_break_store()` parses input but always clears the block-break bit regardless of value. Start with `xtmr_manager_init()` and the sysfs attributes.

## `sources/bpf-next/drivers/mmc/Kconfig`
- Purpose: top-level Kconfig menu for the MMC/SD/SDIO subsystem.
- Important symbols/configuration: `menuconfig MMC` is the global feature gate, depends on `HAS_IOMEM`, and pulls in `drivers/mmc/core/Kconfig` plus `drivers/mmc/host/Kconfig`.
- Dependencies: build-time only; no runtime logic here.
- Integration role: this is the root switch that makes the core and host-driver menus visible and buildable.
- Risks/study notes: almost all later files are guarded directly or indirectly by `CONFIG_MMC`; read this alongside the two Makefiles to understand build composition.

## `sources/bpf-next/drivers/mmc/Makefile`
- Purpose: top-level Kbuild entry for the MMC subsystem.
- Important symbols/configuration: `obj-$(CONFIG_MMC) += core/` and `obj-$(subst m,y,$(CONFIG_MMC)) += host/`.
- Dependencies: standard kernel Kbuild behavior.
- Integration role: always descends into `host/` when MMC support is enabled, while `core/` follows the actual tristate value.
- Risks/study notes: the `subst m,y` pattern is easy to miss but important for understanding why host subdir processing is not tied one-to-one to the core object mode.

## `sources/bpf-next/drivers/mmc/core/Kconfig`
- Purpose: Kconfig for MMC core features, block driver, test/debug options, power-sequencing helpers, and inline crypto.
- Important symbols/configuration: `PWRSEQ_*` tristates, `MMC_BLOCK`, `MMC_BLOCK_MINORS`, `SDIO_UART`, `MMC_TEST`, and `MMC_CRYPTO`.
- Dependencies: several options depend on `OF`, `BLOCK`, `TTY`, `BLK_INLINE_ENCRYPTION`, or specific WLAN/BT SDIO drivers.
- Integration role: controls which optional source files from `core/Makefile` are built and which runtime features appear in the block/core code.
- Risks/study notes: `MMC_BLOCK` defaults to `y` and effectively defines the user-visible storage path; `MMC_CRYPTO` is compile-time gated and later becomes stubbed no-ops when disabled.

## `sources/bpf-next/drivers/mmc/core/Makefile`
- Purpose: Kbuild composition for MMC core objects.
- Important symbols/configuration: `mmc_core-y` aggregates bus/host/card/SD/SDIO/core pieces; optional additions include `pwrseq.o`, `debugfs.o`, `crypto.o`, `mmc_block.o`, `mmc_test.o`, and `sdio_uart.o`.
- Dependencies: follows Kconfig symbols such as `CONFIG_OF`, `CONFIG_DEBUG_FS`, `CONFIG_MMC_BLOCK`, and `CONFIG_MMC_CRYPTO`.
- Integration role: shows the structural split between the core library object `mmc_core.o`, the block driver `mmc_block.o`, and optional helpers/modules.
- Risks/study notes: useful as a roadmap; `block.c`, `core.c`, `bus.c`, `host.c`, and `debugfs.c` are the central files for subset A.

## `sources/bpf-next/drivers/mmc/core/block.c`
- Purpose: MMC block driver plus RPMB character-device support; implements gendisk lifecycle, raw ioctl paths, request issuing/completion, partition handling, erase/trim/flush, CQE/HSQ recovery, and debug/sysfs hooks.
- Important symbols: `struct mmc_blk_data` is the main per-disk state; `struct mmc_rpmb_data` wraps RPMB char devices; `mmc_blk_mq_issue_rq()` is the main request dispatcher; `__mmc_blk_ioctl_cmd()` handles raw MMC command passthrough; `mmc_blk_probe()`/`mmc_blk_remove()` bind the driver to `struct mmc_card`.
- Dependencies/config: depends on core MMC/card/host APIs, block layer, RPMB framework, runtime PM, debugfs, CQE support, and `CONFIG_COMPAT`/`CONFIG_DEBUG_FS`; build is gated by `CONFIG_MMC_BLOCK`.
- Integration role: this is the main storage-facing layer for MMC/SD cards. It registers block major `MMC_BLOCK_MAJOR`, an RPMB bus/chrdev range, exposes sysfs/debugfs, manages partition switching, and translates block requests into MMC commands.
- Risks/study notes: this file is highly stateful and concurrency-heavy: krefs, open locking, per-request retries, partition cache updates, runtime PM, CQE recovery, and raw userspace ioctls all interact. Good study anchors are `mmc_blk_alloc_req()`, `mmc_blk_mq_issue_rq()`, `mmc_blk_mq_rw_recovery()`, `mmc_route_rpmb_frames()`, and `mmc_blk_ioctl_*()`.

## `sources/bpf-next/drivers/mmc/core/block.h`
- Purpose: internal header exposing the block-layer request/recovery entry points used by the MMC queue code.
- Important symbols: declarations for `mmc_blk_mq_issue_rq()`, `mmc_blk_mq_complete()`, `mmc_blk_mq_recovery()`, `mmc_blk_cqe_recovery()`, and `mmc_blk_mq_complete_work()`.
- Dependencies: forward-declares `struct mmc_queue`, `struct request`, `struct work_struct`, and `enum mmc_issued`.
- Integration role: narrow contract between `block.c` and the queue implementation.
- Risks/study notes: behavior is opaque from the header alone; correctness depends on the queue code honoring the block driver’s recovery/completion model.

## `sources/bpf-next/drivers/mmc/core/bus.c`
- Purpose: implements the MMC bus type, card device model plumbing, uevents, driver registration, and card add/remove lifecycle.
- Important symbols: `mmc_bus_type`, `mmc_register_driver()`, `mmc_alloc_card()`, `mmc_add_card()`, and `mmc_remove_card()`; sysfs attribute `type`; uevent builder adds `MMC_TYPE`, `MMC_NAME`, `SDIO_*`, and `MODALIAS=mmc:block`.
- Dependencies/config: depends on device core, runtime PM, OF, SDIO CIS helpers, and host bus ops.
- Integration role: this file is the glue between detected cards and per-card drivers like `mmcblk`; it also manages card debugfs setup and undervoltage notifier registration for supported eMMC cards.
- Risks/study notes: add/remove paths span device-core state, debugfs, OF child-node association, and CQE disable; tracing `mmc_add_card()` and `mmc_remove_card()` clarifies how the card object becomes a driver-model device.

## `sources/bpf-next/drivers/mmc/core/bus.h`
- Purpose: internal bus-layer declarations for MMC card devices and MMC media drivers.
- Important symbols: `struct mmc_driver`, registration helpers, card allocation/add/remove prototypes, and the `MMC_DEV_ATTR()` macro for simple read-only card attributes.
- Dependencies: device/sysfs types plus `struct mmc_host` and `struct mmc_card`.
- Integration role: defines the contract that `mmcblk` and other card-level drivers implement.
- Risks/study notes: `MMC_DEV_ATTR()` hides repetitive sysfs boilerplate; useful when cross-reading card-specific attribute definitions elsewhere.

## `sources/bpf-next/drivers/mmc/core/card.h`
- Purpose: private card-layer helpers: state-bit macros, fixup definitions, vendor IDs, and quirk accessors.
- Important symbols: state flags like `MMC_STATE_PRESENT` and helpers such as `mmc_card_removed()`; `struct mmc_fixup` and macros like `MMC_FIXUP`, `SDIO_FIXUP`, `SDIO_FIXUP_COMPATIBLE`; many inline quirk predicates.
- Dependencies: builds on `linux/mmc/card.h`.
- Integration role: shared metadata layer used across core, bus, and block code to interpret card state and apply vendor-specific quirks/fixups.
- Risks/study notes: fixup matching is intentionally broad and can alter behavior globally for matched cards; the many inline quirk checks are worth recognizing when reading request/error paths elsewhere.

## `sources/bpf-next/drivers/mmc/core/core.c`
- Purpose: central MMC core implementation for request execution, CQE flow, host claiming/runtime PM, voltage/power/timing control, card detection/rescan, erase/trim logic, and reset helpers.
- Important symbols: request path `mmc_start_request()`, `mmc_wait_for_req()`, `mmc_request_done()`, CQE helpers `mmc_cqe_start_req()`/`mmc_cqe_recovery()`, power/voltage helpers `mmc_power_up()`/`mmc_set_uhs_voltage()`, detection path `mmc_rescan()`, and erase path `mmc_erase()`.
- Dependencies/config: pulls in host ops, bus ops, SD/SDIO/MMC op helpers, slot GPIO, pwrseq, runtime PM, tracepoints, and optional `CONFIG_FAIL_MMC_REQUEST` fault injection.
- Integration role: this is the subsystem backbone that host drivers and card/block drivers both rely on. It mediates hardware ops, command preparation, retuning, and attach/detach behavior.
- Risks/study notes: very stateful code around `host->claimed`, retune hold/release, CQE on/off, and card removal races. Useful reading order: `mmc_start_request()` -> `mmc_wait_for_req_done()` -> `mmc_request_done()`, then `mmc_rescan()` and `mmc_erase()`.

## `sources/bpf-next/drivers/mmc/core/core.h`
- Purpose: private header for core cross-file APIs and inline helpers.
- Important symbols: `struct mmc_bus_ops`, request/power/detection prototypes, claim/release helpers, cache helpers, erase helpers, and small inlines like `mmc_claim_host()`, `mmc_pre_req()`, and `mmc_sector_mod()`.
- Dependencies: shared by most files under `drivers/mmc/core/`.
- Integration role: defines the internal contract among host, bus, block, crypto, and card code.
- Risks/study notes: many functions require the host to be claimed or retuning state to be managed correctly; those invariants are documented only implicitly by call patterns in `core.c`/`block.c`.

## `sources/bpf-next/drivers/mmc/core/crypto.c`
- Purpose: inline-encryption glue for MMC request queues.
- Important symbols: `mmc_crypto_set_initial_state()`, `mmc_crypto_setup_queue()`, and `mmc_crypto_prepare_req()`.
- Dependencies/config: active only when the host advertises `MMC_CAP2_CRYPTO`; uses block crypto APIs and the host’s `crypto_profile`.
- Integration role: reprograms keys after reset, registers the queue with blk-crypto, and propagates per-request crypto context/keyslot into `struct mmc_request`.
- Risks/study notes: small but security-relevant; if host caps or config are missing, encryption plumbing silently does nothing.

## `sources/bpf-next/drivers/mmc/core/crypto.h`
- Purpose: declaration/stub header for MMC inline-encryption support.
- Important symbols: prototypes under `CONFIG_MMC_CRYPTO`, otherwise inline no-op fallbacks.
- Dependencies/config: compile-time gate on `CONFIG_MMC_CRYPTO`.
- Integration role: lets the rest of the MMC stack call crypto hooks unconditionally without scattered `#ifdef`s.
- Risks/study notes: behavior differences are entirely compile-time; easy to overlook if tracing why crypto setup is absent.

## `sources/bpf-next/drivers/mmc/core/debugfs.c`
- Purpose: debugfs support for MMC hosts and cards, including optional fault injection and writable runtime tuning knobs.
- Important symbols: `mmc_add_host_debugfs()`, `mmc_add_card_debugfs()`, `mmc_ios_show()`, writable `clock`, `caps`, `caps2`, `err_stats`, and optional `fail_mmc_request`.
- Dependencies/config: depends on `CONFIG_DEBUG_FS`; fault injection pieces additionally depend on `CONFIG_FAIL_MMC_REQUEST`.
- Integration role: exposes host/card state for debugging and basic fault injection without changing production fast paths.
- Risks/study notes: writable debugfs nodes can materially alter runtime behavior (`clock`, capability bits, error stats), so this is diagnostic code with real side effects. Good anchors are `mmc_ios_show()` and `mmc_add_host_debugfs()`.

## `sources/bpf-next/drivers/mmc/core/host.c`
- Purpose: MMC host object lifecycle, host class registration, retuning state machine, DT/property parsing, voltage-range parsing, and host add/remove orchestration.
- Important symbols: class `mmc_host_class`, retune helpers like `mmc_retune_enable()`/`mmc_retune()`, DT parsers `mmc_of_parse()` and `mmc_of_parse_voltage()`, allocators `mmc_alloc_host()`/`devm_mmc_alloc_host()`, and `mmc_add_host()`/`mmc_remove_host()`.
- Dependencies/config: uses OF/device properties, slot GPIO, pwrseq, debugfs, runtime PM, LED triggers, and IDA/alias numbering.
- Integration role: host drivers call into this file to obtain a standardized `struct mmc_host`, parse common firmware properties, validate capabilities, register the class device, and kick off scanning.
- Risks/study notes: host capability bits are normalized here, sometimes by dropping unsupported modes instead of failing; retuning logic is central and interacts with request paths in `core.c` and `block.c`. Start with `mmc_alloc_host()`, `mmc_of_parse()`, and `mmc_add_host()`.

## `sources/bpf-next/drivers/mmc/core/host.h`
- Purpose: internal host-layer declarations and small capability/retune helpers.
- Important symbols: prototypes for host-class and retune functions plus inline helpers like `mmc_retune_hold_now()`, `mmc_host_can_cmd23()`, `mmc_host_can_done_complete()`, and timing predicates such as `mmc_card_hs200()`.
- Dependencies: `linux/mmc/host.h` and shared card/host state.
- Integration role: lightweight utility header used throughout the MMC core and block layers.
- Risks/study notes: helpers directly inspect mutable host/card state; callers still need correct locking/claiming discipline from the surrounding core APIs.
