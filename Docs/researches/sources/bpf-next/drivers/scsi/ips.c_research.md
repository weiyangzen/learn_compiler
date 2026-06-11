# Research: sources/bpf-next/drivers/scsi/ips.c

Source group: `group-003212-e0b093926d50`
Grouped report: `Docs/researches/groups/group-003212-e0b093926d50_research.md`

## `sources/bpf-next/drivers/scsi/ips.c`

- **Purpose:** Linux SCSI low-level driver for IBM/Adaptec ServeRAID PCI adapters. It binds to a small PCI ID table, initializes controller families (`Copperhead`, `Morpheus`, `Marco`), exposes logical drives through the SCSI midlayer, supports physical-device DCDB passthrough, cache flush/reboot handling, FFDC reporting, and BIOS/firmware flashing.

- **Important symbols/configuration:**
  - `ips_driver_template`: SCSI host template wiring `queuecommand`, error handlers, proc info hooks, geometry, queue limits, and `ips_sdev_configure`.
  - `ips_pci_driver` / `ips_pci_table`: PCI probe/remove integration and hotplug entry points.
  - Global controller state: `ips_sh[]`, `ips_ha[]`, `ips_num_controllers`, `ips_next_controller`, `ips_hotplug`.
  - Boot/module options: `ips_setup()` parses `noi2o`, `nommap`, `ioctlsize`, `cdboot`, `maxcmds`; module param `ips` mirrors boot arg `ips=`.
  - Family dispatch: `ips_setup_funclist()` fills `ha->func.*` with controller-specific init/reset/issue/status/interrupt routines.
  - Command flow core: `ips_queue_lck()` -> `ips_next()` -> `ips_send_cmd()` -> family-specific `issue()` -> ISR `do_ipsintr()`/`ips_intr_*()` -> `ips_chkstatus()`/`ips_done()`.
  - Internal/admin paths: `ips_make_passthru()`, `ips_usrcmd()`, `ips_cleanup_passthru()`, `ips_flash_*()`, `ips_read_*()`, `ips_write_driver_status()`, `ips_ffdc_*()`.

- **Dependencies and interfaces:**
  - Heavy kernel coupling: PCI, DMA API, IRQ API, reboot notifier, SCSI midlayer (`scsi_cmnd`, queue depth, sense handling, SG/DMA mapping).
  - Hardware ABI is defined through `ips.h` structures/macros and adapter register offsets; this file assumes exact command block and status queue layouts.
  - Uses DMA-coherent buffers for inquiry/config/NVRAM/ioctl/SCB/SG/status structures; logical and physical commands are translated into controller-native command formats.

- **Integration role:**
  - Probe path is split into `ips_init_phase1()` and `ips_init_phase2()`: map BARs, allocate per-adapter state/buffers, choose DMA mask, select controller ops, initialize/reset hardware, request IRQ, bootstrap with one SCB, then allocate full SCB pool.
  - Runtime path multiplexes three workloads:
    - logical-drive SCSI emulation (`INQUIRY`, `READ_CAPACITY`, `MODE_SENSE`, etc.),
    - physical-device DCDB commands on nonzero buses,
    - adapter passthrough/ioctl commands with priority scheduling.
  - Shutdown/error path flushes cache on host removal and reboot (`ips_release()`, `ips_halt()`), and escalates from flush to physical reset in `__ips_eh_reset()`.

- **Risks / notable edge cases:**
  - `ips_enable_int_copperhead()` appears to reverse `outb()` arguments (`outb(ha->io_addr + IPS_REG_HISR, IPS_BIT_EI)`), unlike the rest of the file; if reachable, that is a likely bug.
  - Large portions rely on polling loops with `MDELAY`/`udelay` (`ips_init_*`, flash routines, `ips_wait`, `ips_flush_and_reset`), which can stall CPU for long periods.
  - Queueing/locking is intricate: `host_lock`, local IRQ disabling, and manual queue lists (`host_scribble`, custom SCB/copp queues) make race analysis important, especially around resets and passthrough completion.
  - Admin/flash paths are privileged and high-risk: `ips_flash_copperhead()`, BIOS erase/program/verify, shared global flash buffer `ips_FlashData`, and packet reassembly need careful bounds/lifetime review.
  - Status/result handling is split between `ips_chkstatus()` and `ips_map_status()`; logical-drive emulation and physical DCDB error mapping behave differently, so regressions can be subtle.
  - Verification of flashed BIOS checks adapter contents/checksum, not buffer equality byte-for-byte.

- **Study notes:**
  - Read this file as four layers: probe/init, command construction, interrupt completion, and service/admin commands.
  - The last SCB (`ha->scbs[ha->max_cmds - 1]`) is repeatedly reserved for internal synchronous commands; that convention matters throughout init/reset/flush paths.
  - `ips_send_cmd()` is the main protocol bridge: it emulates logical SCSI locally, builds RAID I/O commands for bus 0, and DCDB/tape commands for physical buses.
  - `ips_fill_scb_sg_single()` plus `ips_done()` implement request breakup when transfer size exceeds controller limits; this is central to large-I/O behavior.
  - Controller-family differences are mostly isolated behind `ha->func.*`; that dispatch table is the best entry point for understanding hardware-specific behavior.
