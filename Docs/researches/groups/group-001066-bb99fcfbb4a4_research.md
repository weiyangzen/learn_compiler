## `sources/bpf-next/drivers/block/mtip32xx/mtip32xx.c`
- Purpose: full PCIe block driver for Micron P320/P420-family SSDs, implemented as an AHCI-like SATA/NV cache controller with custom quirks, blk-mq request handling, ATA pass-through ioctls, power management, and debugfs/sysfs surfaces.
- Important symbols/configuration: `mtip_pci_probe()`/`mtip_pci_remove()` own device lifetime; `mtip_hw_init()`/`mtip_hw_exit()` bring up MMIO, DMA areas, IRQ, port state; `mtip_block_initialize()` creates `blk_mq_tag_set`, disk, and service thread; `mtip_queue_rq()` and `mtip_hw_submit_io()` build NCQ FISes and PRD tables; `mtip_exec_internal_command()` serializes reserved/internal ATA commands; `mtip_handle_irq()` plus `mtip_workq_sdbfx()` complete commands; `mtip_handle_tfe()` is the main taskfile-error recovery path.
- Dependencies: Linux PCI, blk-mq, ATA/AHCI register model, DMA mapping, kthread/workqueue, NUMA helpers, sysfs/debugfs, and register/flag/layout definitions from `mtip32xx.h`.
- Integration role: this is the implementation body behind the header’s hardware structs and flags. It bridges probe-time PCI setup to runtime block I/O, internal ATA management commands (`IDENTIFY`, `READ LOG EXT`, SMART, security erase), interrupt demux, timeout recovery, and PM hooks.
- Behavior highlights: one reserved tag (`MTIP_TAG_INTERNAL`) is used for internal commands; normal I/O is NCQ-tagged and retried (`MTIP_MAX_RETRIES`); paused I/O is staged in `cmds_to_issue` and later drained by `mtip_service_thread()`; rebuild state delays disk publication until `mtip_ftl_rebuild_poll()` finishes; device status is exposed via sysfs `status` and debugfs `flags`/`registers`.
- Risks: concurrency is dense and stateful, especially around `port->flags`, `dd_flag`, IRQ worker accounting, service-thread wakeups, and command reissue during error handling; reset/error paths can complete, retry, or retire commands after broad hardware state changes; surprise-removal detection relies on config-space reads and many early exits; direct user ATA ioctls execute privileged hardware commands and are error-prone by design.
- Study notes: trace the main happy path as `probe -> mtip_block_initialize -> blk-mq queue_rq -> interrupt completion`; then separately study the control path `ioctl/internal command -> quiesce -> reserved request -> legacy/D2H completion`; finally read `mtip_handle_tfe()` and `mtip_service_thread()` together, since most nontrivial behavior lives in their interaction.

## `sources/bpf-next/drivers/block/mtip32xx/mtip32xx.h`
- Purpose: hardware/software contract for the Micron SSD driver: device IDs, limits, timeouts, flag bits, tag math, ATA FIS layout, AHCI command header/PRD layout, and the core in-memory driver structs.
- Important symbols/configuration: `MTIP_MAX_SLOT_GROUPS`, `MTIP_MAX_COMMAND_SLOTS`, `MTIP_MAX_SG`, `MTIP_TAG_INTERNAL`, timeout constants, rebuild constants, and `MTIP_DDF_STOP_IO`/`MTIP_PF_PAUSE_IO` define most runtime policy. `DEFINE_HANDLER(group)` generates per-slot-group ISR workqueue callbacks.
- Dependencies: ATA types, blk status/request infrastructure, IRQ/work structs, config controlled by `DEBUG` and `CONFIG_COMPAT` in the C file.
- Integration role: all major runtime structs (`smart_attr`, `host_to_dev_fis`, `mtip_cmd_hdr`, `mtip_cmd_sg`, `mtip_cmd`, `mtip_port`, `driver_data`) are shared by probe, I/O submit, interrupt, reset, and ioctl code in `mtip32xx.c`.
- ABI/binary-tooling relevance: `host_to_dev_fis`, `mtip_cmd_hdr`, and `mtip_cmd_sg` must match device DMA layout exactly; comments document bit-level requirements such as 128-byte command table alignment and 8-byte data alignment constraints.
- Risks: many state bits are packed into plain `unsigned long` fields and depend on disciplined atomic bitops; `struct mtip_cmd` overlays scatterlist storage with internal-command metadata through a union, so call-path separation matters.
- Study notes: understand this file before the `.c` file; most of the driver’s complexity comes from how these layout definitions map blk-mq requests into controller-visible FIS/header/PRD memory.

## `sources/bpf-next/drivers/block/n64cart.c`
- Purpose: minimal read-only platform block driver for exposing an N64 cartridge address range as a disk using the PI DMA engine.
- Important symbols/configuration: module params `start` and `size` define the exposed window; `reg_base` points at the PI register block; `n64cart_do_bvec()` maps a bio segment for DMA and programs `PI_DRAM_REG`, `PI_CART_REG`, and `PI_WRITE_REG`; `n64cart_submit_bio()` iterates the bio synchronously.
- Dependencies: platform driver resource mapping, direct DMA mapping of bio vectors, block layer `submit_bio` interface, PI register semantics encoded locally.
- Integration role: simple embedded driver with no queueing model beyond per-bio synchronous processing. Probe creates one `gendisk`, marks it read-only, no partitions, and no explicit teardown path is implemented.
- Risks: `reg_base` is global, so the code is effectively single-instance; DMA completion is polled with busy-wait loops; alignment is only `WARN_ON_ONCE`, not enforced as hard failure before DMA; there is no write path or hotplug/unload logic.
- Study notes: this is useful as a compact example of a block driver using `submit_bio` directly instead of blk-mq. The core execution path is probe-time disk creation plus `bio_for_each_segment()` DMA pulls from cart space into RAM.

## `sources/bpf-next/drivers/block/nbd.c`
- Purpose: network block device core driver, exporting block devices backed by TCP or Unix stream sockets, with both legacy ioctl control and generic-netlink control paths.
- Important symbols/configuration: `nbd_device` owns disk/tagset/config/workqueues; `nbd_config` carries connection array, geometry, flags, debugfs state, and reconnect policy; `nbd_sock` tracks one transport plus transmit serialization and partial-send recovery; `nbd_cmd` stores per-request state (`INFLIGHT`, `REQUEUED`, `PARTIAL_SEND`, cookie, retry count).
- Dependencies: blk-mq, sockets, kernel send/recv APIs, generic netlink (`nbd_genl_family`), debugfs, device sysfs attrs (`pid`, `backend`), and protocol structs/flags from `linux/nbd.h` and `linux/nbd-netlink.h`.
- Integration role: request path is `nbd_queue_rq() -> nbd_handle_cmd() -> nbd_send_cmd()`; receive path is per-socket `recv_work()` reading `struct nbd_reply`, locating the request by unique tag+cookie, optionally reading payload, then completing the blk request. Control plane is split between ioctls (`NBD_SET_SOCK`, `NBD_DO_IT`, etc.) and netlink (`CONNECT`, `DISCONNECT`, `RECONFIGURE`, `STATUS`).
- Behavior highlights: supports multi-connection devices, fallback to surviving sockets, reconnect of dead sockets, optional disconnect-on-close, destroy-on-disconnect, backend identifier matching, and runtime queue-limit updates from server flags such as trim/flush/FUA/write-zeroes.
- Risks: correctness depends on careful interaction between request timeouts, partial sends, reply cookies, socket replacement, and refcounted config lifetime; many paths intentionally return `BLK_STS_OK` after requeueing or scheduling pending work to avoid tag/protocol mismatches; teardown is deliberately asynchronous in places (`nbd_del_wq`) to avoid deadlocks.
- Study notes: read it in three slices: device/config lifetime (`nbd_dev_add`, `nbd_open`, `nbd_config_put`), transmit/timeout/requeue mechanics (`nbd_send_cmd`, `nbd_xmit_timeout`, `nbd_pending_cmd_work`), then netlink orchestration (`nbd_genl_connect`/`disconnect`/`reconfigure`). The cookie+tag handle scheme is central to reply validation.

## `sources/bpf-next/drivers/block/null_blk/Kconfig`
- Purpose: Kconfig entry points for the null block test driver.
- Important symbols/configuration: `BLK_DEV_NULL_BLK` enables the driver and selects `CONFIGFS_FS`; `BLK_DEV_NULL_BLK_FAULT_INJECTION` adds configfs-driven fault injection and depends on both the driver and `FAULT_INJECTION_CONFIGFS`.
- Dependencies: configfs is mandatory even for the base driver; fault injection support is an optional extension.
- Integration role: this file controls whether the `null_blk` directory builds at all and whether fault injection code in `main.c` is compiled.
- Risks: none in logic; the main implication is feature gating.
- Study notes: pair this with `Makefile` and the `#ifdef CONFIG_BLK_DEV_NULL_BLK_FAULT_INJECTION` blocks in `main.c`.

## `sources/bpf-next/drivers/block/null_blk/Makefile`
- Purpose: build wiring for the null block driver.
- Important symbols/configuration: always builds `main.o` into `null_blk.o` when `CONFIG_BLK_DEV_NULL_BLK=y/m`; adds `trace.o` only when both zoned support and tracing are enabled; adds `zoned.o` whenever `CONFIG_BLK_DEV_ZONED` is enabled; `ccflags-y += -I$(src)` makes local trace headers available.
- Dependencies: conditional compilation ties zoned support to separate source files and tracepoints.
- Integration role: explains why `main.c` can call zoned helpers declared in `null_blk.h` and why trace code is only present for zoned builds.
- Risks: trace support is not standalone; it is coupled to zoned builds in this Makefile.
- Study notes: use this file to understand which helpers in `null_blk.h` are real vs stubbed based on config.

## `sources/bpf-next/drivers/block/null_blk/main.c`
- Purpose: main implementation of the null block test driver, including module parameters, configfs-managed device instances, blk-mq request handling, optional memory backing, cache emulation, throttling, badblocks, polling, timer/softirq completion modes, and optional zoned-device integration.
- Important symbols/configuration: global module params (`g_submit_queues`, `g_poll_queues`, `g_memory_backed`, `g_discard`, `g_cache_size`, `g_zoned`, `g_irqmode`, `g_shared_tags`, etc.) seed default device configs; `NULLB_DEVICE_ATTR(...)` generates configfs attributes; `null_add_dev()` materializes a configured device; `null_queue_rq()` is the blk-mq submit entry; `null_process_cmd()`/`null_handle_cmd()` implement request semantics; `null_handle_flush()`, `null_handle_discard()`, and memory-copy helpers implement the in-memory backend.
- Dependencies: configfs subsystem, blk-mq, hrtimers, radix trees, badblocks, optional fault injection, optional zoned helpers from `zoned.o`, and layouts from `null_blk.h`.
- Integration role: this file is both the control plane and the data plane. Configfs groups create `nullb_device` objects, `power` toggles call `null_add_dev()`/`null_del_dev()`, and runtime I/O is dispatched through blk-mq ops defined here.
- Behavior highlights: can run as pure synthetic completion, memory-backed RAM disk, cached write-back device, bandwidth-throttled device, badblocks-injecting device, or zoned test target; supports queue-count live updates through `blk_mq_update_nr_hw_queues()`.
- Risks: many behaviors change based on config combinations, and some are sanitized at runtime (`discard` disabled without memory backing, queue mode forced away from legacy modes, queue counts capped); memory-backed cache code mixes radix-tree mutation with lock dropping/reacquisition and page state bits (`LOCK`/`FREE`), so it is a likely hotspot when studying race behavior.
- Study notes: start with `null_validate_conf()` and `null_add_dev()` to see how a device is shaped, then `null_queue_rq()` and `null_handle_cmd()` for request flow, then the configfs `power` attribute and generated `NULLB_DEVICE_ATTR` handlers to understand runtime reconfiguration limits.

## `sources/bpf-next/drivers/block/null_blk/null_blk.h`
- Purpose: shared types and declarations for the null block driver, including per-command, per-queue, per-device, and per-instance state plus zoned helper declarations.
- Important symbols/configuration: `struct nullb_cmd` carries completion status, timeout mode, queue pointer, and timer; `struct nullb_queue` holds poll/requeue state; `struct nullb_device` stores configfs state, backend configuration, cache/data radix trees, badblocks, zoned metadata, queue counts, and feature toggles; `struct nullb` is the live disk instance with tag set, queue pointer, timers, and locks.
- Dependencies: blk-mq, configfs, hrtimer, badblocks, optional zoned build paths.
- Integration role: ties `main.c`, `trace.h`, and optional zoned code together. The public helper prototypes show which parts of request processing can be delegated to zoned code or shared helpers.
- ABI/binary-tooling relevance: mostly internal kernel structs, but layout stability matters for tracepoint field access and the split between persistent config (`nullb_device`) and active runtime instance (`nullb`).
- Risks: `nullb_device` mixes immutable-ish config with mutable runtime counters and feature bits; zoned support is conditionally stubbed, so callers must tolerate `-ENODEV`/`-EOPNOTSUPP` on non-zoned builds.
- Study notes: this header is the map for `main.c`; the distinction between `nullb_device` and `nullb` is especially important.

## `sources/bpf-next/drivers/block/null_blk/trace.c`
- Purpose: tiny trace helper implementation for null_blk tracepoints.
- Important symbols/configuration: `nullb_trace_disk_name()` appends `disk=<name>` into a `trace_seq` and returns the buffer pointer for use by tracepoint pretty-printers.
- Dependencies: tracepoint infrastructure and `trace.h`.
- Integration role: shared formatting utility used by tracepoint macros in `trace.h`.
- Risks: minimal; it assumes caller-provided `name` storage is valid.
- Study notes: this exists only to keep tracepoint print formatting out of macro bodies.

## `sources/bpf-next/drivers/block/null_blk/trace.h`
- Purpose: tracepoint definitions for null_blk, currently centered on zoned-device operations and zone reporting.
- Important symbols/configuration: `TRACE_EVENT(nullb_zone_op, ...)` records request op, zone number, and zone condition; `TRACE_EVENT(nullb_report_zones, ...)` records zone-report activity; `__assign_disk_name()` snapshots `disk_name`; `__print_disk_name()` routes through `nullb_trace_disk_name()`.
- Dependencies: Linux tracepoint macros, `trace_seq`, and null_blk types from `null_blk.h`.
- Integration role: compiled into trace support when enabled by the Makefile/config combination, giving observability into zoned paths without altering request logic.
- Risks: tracepoints depend on callers passing valid `nullb`/`cmd` objects; otherwise low-risk instrumentation-only code.
- Study notes: the comments explain why `__field_struct(enum req_op, op)` is used instead of `__field()`, which is a useful kernel tracing detail.
