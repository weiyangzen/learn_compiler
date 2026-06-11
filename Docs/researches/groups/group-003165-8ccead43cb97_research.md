## `sources/bpf-next/drivers/s390/scsi/zfcp_reqlist.h`
- Purpose: lock-protected hash table for pending `zfcp_fsf_req` objects, keyed by 64-bit `req_id`.
- Important symbols: `ZFCP_REQ_LIST_BUCKETS` fixed at `128`; `struct zfcp_reqlist` holds one `spinlock_t` plus bucketed `list_head`s; `zfcp_reqlist_hash()` is a modulo hash.
- Core operations: `alloc/free`, `find`, `find_rm`, `add`, `move`, and `apply_for_all`. `_zfcp_reqlist_find()` is the unlocked helper; public lookup/removal wrappers take `lock` with `spin_lock_irqsave`.
- Dependencies: Linux list and spinlock primitives, `kzalloc_obj()/kfree()`, and an externally defined `struct zfcp_fsf_req` with `req_id` and `list` fields.
- Integration role: shared request-tracking utility used by zfcp command submission and error-handling paths to locate in-flight FSF requests.
- Risks: `zfcp_reqlist_isempty()` is unlocked, so `zfcp_reqlist_free()` assumes external quiescence; `apply_for_all()` explicitly forbids list mutation while iterating; returned pointers from `find()` are not refcounted and may need higher-level synchronization.
- Study notes: the bucket order optimization in `add()` assumes monotonically increasing request IDs and favors lookup of older requests from list head.

## `sources/bpf-next/drivers/s390/scsi/zfcp_scsi.c`
- Purpose: SCSI midlayer and FC transport integration for zfcp, including I/O dispatch, device lifecycle, error handling, host registration, rport management, protection setup, and FC host statistics.
- Important configuration: module params `queue_depth`, `dif`, `dix`, and `allow_lun_scan`; `zfcp_scsi_host_template` defines queue/eh hooks, scatter-gather limits, sysfs groups, and initiator mode.
- Core symbols/functions: `zfcp_scsi_queuecommand()` gates command submission on rport readiness and zfcp status, then calls `zfcp_fsf_fcp_cmnd()`. `zfcp_scsi_sdev_init()/destroy()` bind SCSI devices to zfcp ports/units and kick ERP reopen. EH paths implement abort, LUN reset, target reset, host reset, and sysfs host reset.
- Dependencies: heavy coupling to `zfcp_ext.h`, `zfcp_fc.h`, `zfcp_dbf.h`, `zfcp_reqlist.h`, SCSI FC transport helpers, ERP routines, QDIO sizing, and FSF command helpers.
- Integration role: main bridge between zfcp adapter/port/unit state and generic SCSI/FC infrastructure. Also manages FC host metadata/statistics and remote-port registration via workqueue-driven add/remove.
- Risks: multiple concurrency domains overlap (`abort_lock`, port list locks, reqlist lock, worker scheduling); `host_scribble` is used as request ID storage and must stay coherent with abort logic; rport work relies on `get_device()/put_device()` discipline; task-management success triggers in-memory nulling of outstanding request `data`, so higher layers must tolerate late completions.
- Study notes: protection support is feature-gated twice, by module params and adapter capability bits; stats reset stores a baseline snapshot and later computes deltas if hardware reset timing permits.

## `sources/bpf-next/drivers/s390/scsi/zfcp_sysfs.c`
- Purpose: sysfs surface for zfcp adapters, ports, units, and SCSI devices, including status reporting, recovery controls, rescan/remove actions, latency metrics, diagnostics, and shost utilization data.
- Important symbols/macros: attribute generators `ZFCP_DEV_ATTR`, `ZFCP_DEFINE_ATTR*`, `ZFCP_DEFINE_LATENCY_ATTR`, `ZFCP_DEFINE_SCSI_ATTR`, `ZFCP_SHOST_ATTR`; global `DEFINE_MUTEX(zfcp_sysfs_port_units_mutex)` coordinates port/unit removal versus unit creation and `sdev_init`.
- Core behaviors: writable `failed` attributes trigger ERP reopen/reset flows; `port_rescan` schedules and flushes `scan_work`; `port_remove` validates port quiescence before list removal and `device_unregister`; latency attributes expose/reset min/max/sum/counter fields under `latencies.lock`; diagnostics expose FC security, B2B credit, and SFP data from cached diagnostic buffers.
- Dependencies: zfcp ERP, diagnostics, FSF exchange helpers, SCSI host/device conversion helpers, `zfcp_unit_*`, `zfcp_ccw_adapter_by_cdev()`, and FC security formatting utilities.
- Integration role: operational control plane for admin-triggered recovery, scanning, and telemetry across the zfcp stack.
- Risks: several store paths act synchronously and can block on ERP or work flushing; `port_remove` uses a sentinel `units == -1` state under a mutex to block concurrent additions; correctness depends on documented lock order (`scan_mutex` before `zfcp_sysfs_port_units_mutex`) and host lock scanning.
- Study notes: many “legacy-looking” read-only attributes hardcode `0` for shared/readonly/access-denied cases unless real backing state exists; diagnostics require adapter/port OPEN/UNBLOCKED state and may return `"unknown"` or `-ENOLINK`.

## `sources/bpf-next/drivers/s390/scsi/zfcp_unit.c`
- Purpose: track manually configured zfcp LUNs (`zfcp_unit`) and register/remove corresponding SCSI devices.
- Important symbols: `zfcp_unit_scsi_scan()`, `zfcp_unit_queue_scsi_scan()`, `zfcp_unit_find()`, `zfcp_unit_add()`, `zfcp_unit_remove()`, `zfcp_unit_sdev()`, `zfcp_unit_sdev_status()`.
- Dependencies: `zfcp_sysfs_port_units_mutex`, per-port `unit_list_lock`, device model refcounting, FC rport state, and SCSI lookup/scan/remove helpers.
- Integration role: backing implementation for sysfs `unit_add`/`unit_remove` and for post-rport-open rescans initiated from the SCSI/FC side.
- Risks: add/remove correctness depends on lock ordering and device references; `zfcp_unit_add()` intentionally drops the sysfs mutex before calling `zfcp_unit_scsi_scan()` to avoid lock inversion with `zfcp_scsi_sdev_init()`; removal deletes from the unit list before SCSI/device teardown.
- Study notes: FCP LUN conversion is done through `scsilun_to_int((struct scsi_lun *)&unit->fcp_lun)`, so on-disk/in-memory LUN encoding matters to callers.

## `sources/bpf-next/drivers/s390/virtio/Makefile`
- Purpose: build glue for s390 virtio transport.
- Important configuration: `obj-$(CONFIG_S390_GUEST) += virtio_ccw.o`.
- Dependencies: only built when `CONFIG_S390_GUEST` is enabled.
- Integration role: includes the ccw-based virtio transport in guest builds.
- Risks: none in logic; build visibility is entirely Kconfig-driven.
- Study notes: single-object directory, so all transport functionality lives in `virtio_ccw.c`.

## `sources/bpf-next/drivers/s390/virtio/virtio_ccw.c`
- Purpose: ccw transport implementation for virtio on s390, covering virtqueue setup/teardown, feature negotiation, config/status I/O, interrupt handling, device online/offline lifecycle, and optional adapter-interrupt acceleration.
- Important symbols/configuration: `struct virtio_ccw_device`, `struct virtio_ccw_vq_info`, `struct vcdev_dma_area`, command opcodes like `CCW_CMD_SET_VQ`/`READ_FEAT`/`SET_VIRTIO_REV`, activity flags `VIRTIO_CCW_DOING_*`, revision cap `VIRTIO_CCW_REV_MAX`, module param `no_auto`, and global `virtio_ccw_use_airq`.
- Core subsystems: `ccw_io_helper()` serializes channel I/O and waits on `wait_q`; queue discovery goes through `virtio_ccw_find_vqs()` and `virtio_ccw_setup_vq()`; thin interrupts use `airq_info`, `airq_iv_*`, and summary indicators; classic notifications scan `indicators()` bits in the interrupt handler.
- Dependencies: ccw device APIs, DMA helpers, KVM hypercall notification path, vring/virtio core, s390 airq/tpi/cio infrastructure, and device-tree-free ccw probing via `struct ccw_driver`.
- Integration role: low-level transport that exposes a `virtio_device` to generic virtio drivers while translating operations into ccw channel programs and s390 interrupt models.
- Risks: substantial state-machine complexity around `curr_io`, `err`, hot-unplug/offline, and interrupt races; indicator registration/deregistration must match transport mode; legacy and revisioned queue formats diverge; `virtio_ccw_get_config()`/`set_config()` transfer only `offset + len`, so cache coherency of `vcdev->config` matters.
- Study notes: `virtio_ccw_set_transport_rev()` actively negotiates down from rev 2 to legacy mode on `-EOPNOTSUPP`; `find_vqs()` supports sparse `vqs_info` entries by compressing actual queue indices.

## `sources/bpf-next/drivers/sbus/Makefile`
- Purpose: top-level SBUS driver build entry.
- Important configuration: `obj-$(CONFIG_SBUSCHAR) += char/`.
- Dependencies: gated by `CONFIG_SBUSCHAR`.
- Integration role: delegates all visible content here to the `drivers/sbus/char` subtree.
- Risks: none in code; build inclusion only.
- Study notes: this subset contains only the `char` subdirectory hook.

## `sources/bpf-next/drivers/sbus/char/Kconfig`
- Purpose: Kconfig menu for miscellaneous SPARC/SBUS-adjacent drivers in this subtree.
- Important symbols: `SUN_OPENPROMIO`, `OBP_FLASH`, `TADPOLE_TS102_UCTRL`, `BBC_I2C`, `ENVCTRL`, `DISPLAY7SEG`, `ORACLE_DAX`.
- Dependencies/configuration: several options depend on `SPARC64`; `BBC_I2C`, `ENVCTRL`, and `DISPLAY7SEG` also depend on `PCI`; `ORACLE_DAX` defaults to module.
- Integration role: exposes build-time selection for the platform/misc drivers implemented in neighboring files.
- Risks: dependency split matters because some drivers are mutually platform-specific but not explicitly exclusive.
- Study notes: help text is operationally important here because several interfaces are privileged or firmware-facing (`openprom`, flash, DAX).

## `sources/bpf-next/drivers/sbus/char/Makefile`
- Purpose: object selection for SPARC misc char/platform drivers.
- Important configuration: composite object `bbc-objs := bbc_i2c.o bbc_envctrl.o`; per-config objects map directly from Kconfig options.
- Dependencies: `CONFIG_BBC_I2C` builds `bbc.o` from the two source files above; all others are standalone module/built-in objects.
- Integration role: ties together the BBC I2C core and envctrl helper as a single final object while leaving other drivers separate.
- Risks: object aggregation means symbols shared between `bbc_i2c.c` and `bbc_envctrl.c` are private to that combined module unless exported.
- Study notes: `oradax.o` is built from a single source file despite larger subsystem scope.

## `sources/bpf-next/drivers/sbus/char/bbc_envctrl.c`
- Purpose: environmental control loop for UltraSPARC-III systems using BBC I2C temperature sensors and fan controllers.
- Important symbols: default `cpu_temp_limits`/`amb_temp_limits`, fan register constants, `set_fan_speeds()`, `get_current_temps()`, `analyze_*_temp()`, `kenvctrld()`, and attach/destroy helpers for temp/fan devices.
- Dependencies: BBC I2C transport (`bbc_i2c_*`), MAX1617 register definitions, platform device node names (`temperature`, `fan-control`), kernel thread/poweroff infrastructure.
- Integration role: consumer of the lower-level BBC I2C bus, implementing policy: sample sensors, log warnings, adjust fans, and force orderly shutdown before hardware cutoff.
- Risks: file explicitly warns that bad programming can power systems off; thresholds and fan-policy logic are global/static and assume at most two temp limit sets; linked global lists `all_temps`/`all_fans` are process-wide, not per-bus isolated in policy decisions.
- Study notes: `fan_todo` decisions are aggregated globally by `prioritize_fan_action()`, so one hot sensor can drive all fans to higher speed.

## `sources/bpf-next/drivers/sbus/char/bbc_i2c.c`
- Purpose: low-level BBC I2C controller driver for UltraSPARC-III platforms, plus bus/device attachment helpers consumed by the BBC envctrl code.
- Important symbols: PCF-like control/status bit definitions, `bbc_i2c_attach/detach`, byte/buffer read/write helpers, `wait_for_pin()`, IRQ handler, `attach_one_i2c()`, and `bbc_i2c_probe()/remove()`.
- Dependencies: platform OF resources, raw MMIO via `readb/writeb`, IRQ delivery, `bbc_envctrl_init()/cleanup()`, and internal `bbc_i2c_bus`/`bbc_i2c_client` structures from the local header.
- Integration role: platform driver exposing a proprietary blocking I2C access API rather than Linux’s generic I2C subsystem; initializes child-device table and hands the bus to envctrl.
- Risks: comments note this should eventually use the i2c bus layer; blocking polling/interrupt hybrid with repeated 250ms waits can stall callers; cleanup paths and probe error paths have resource-order sensitivity; the `set_device_claimage` name suggests old code and deserves careful review, though behavior is simple.
- Study notes: `bbc_i2c_getdev()` iterates a fixed `NUM_CHILDREN` array populated from OF child nodes, not dynamic enumeration.

## `sources/bpf-next/drivers/sbus/char/bbc_i2c.h`
- Purpose: shared internal definitions for the BBC I2C core and envctrl policy layer.
- Important symbols: `struct bbc_i2c_client`, `enum fan_action`, `struct bbc_cpu_temperature`, `struct bbc_fan_control`, `struct bbc_i2c_bus`, `NUM_CHILDREN`, and public helper prototypes.
- Dependencies: Linux OF, list, waitqueue, and spinlock types.
- Integration role: ABI between `bbc_i2c.c` and `bbc_envctrl.c`; also documents that register I/O helpers are blocking.
- Risks: `bbc_i2c_bus.devs` is a fixed-size array of 8 child slots; `volatile int waiting` is used for IRQ wakeup state and may warrant scrutiny under modern concurrency expectations.
- Study notes: fan and temperature objects are organized both per-bus (`bp_list`) and globally (`glob_list`), matching the global policy logic in `bbc_envctrl.c`.

## `sources/bpf-next/drivers/sbus/char/display7seg.c`
- Purpose: miscdevice driver for the Sun CP1400/CP1500 7-segment display and alarm/flip bits.
- Important symbols/configuration: module param `sol_compat`; `struct d7s` with MMIO register and remembered default flip state; ioctls `D7SIOCWR`, `D7SIOCRD`, `D7SIOCTM`.
- Dependencies: platform OF matching on `"display7seg"`, miscdevice layer, MMIO access, and hardware bit definitions from `<asm/display7seg.h>`.
- Integration role: user-visible char device exposing direct register-level control with optional Solaris-compatibility behavior.
- Risks: single global `d7s_device` permits only one device instance; release/remove behavior is subtle around flip restoration and `sol_compat`; ioctl path does not validate unknown commands beyond falling through with success `0` if unmatched in switch, since no default error is set.
- Study notes: the code treats OBP property `d7s-flipped?` as authoritative default state and re-applies it on attach and, conditionally, on last close/remove.

## `sources/bpf-next/drivers/sbus/char/envctrl.c`
- Purpose: older Sun SME environment-monitoring driver exposing `/dev/envctrl`, handling temperature/voltage/fan/global-address monitoring over a PCF8584-based I2C controller and running a watchdog thread for CPU overtemperature shutdown.
- Important symbols: extensive PCF8584 control/status constants, monitor-type enums, `struct i2c_child_t`, `envctrl_i2c_read_*` primitives, translation-table handling, `envctrl_read()/ioctl()`, child initialization helpers, and `kenvctrld()`.
- Dependencies: miscdevice interface, raw MMIO I2C access, OF properties (`translation`, `tables`, `channels-description`, `channels-in-use`, warning/shutdown temp), and orderly poweroff.
- Integration role: monolithic legacy driver combining bus access, firmware property decoding, userspace API, and thermal shutdown policy.
- Risks: many global statics (`i2c`, `i2c_childlist`, thresholds, `read_cpu`) make the driver single-instance and not concurrency-friendly; user API uses `file->private_data` as command selector, so read semantics depend on prior ioctl; parsing/translation tables trust firmware-provided layouts; I2C polling loops busy-wait.
- Study notes: there are two monitoring models here: on-demand miscdevice reads for userspace and an internal `kenvctrld` thread that only watches CPU temperature against `shutdown_temperature`.

## `sources/bpf-next/drivers/sbus/char/flash.c`
- Purpose: miscdevice exposing OBP flash contents via read and `mmap`, primarily for firmware update tooling.
- Important symbols: global `flash` descriptor with separate read/write physical regions, `flash_mmap()`, `flash_read()`, `flash_open()/release()`, and `flash_probe()` OF parent checks.
- Dependencies: miscdevice, VM remap APIs, SPARC `upa_readb()`, and platform resources.
- Integration role: privileged low-level access path to flashprom device memory; write support is intentionally via mapped memory, not `write(2)`.
- Risks: extremely hardware-sensitive interface; single global `flash` instance and busy bit serialize access; `mmap` path distinguishes read and write windows based on VMA flags and forbids simultaneous read/write mappings when bases differ.
- Study notes: parent bus name must be `sbus`, `sbi`, or `ebus`; page protection is forced noncached before PFN remap.

## `sources/bpf-next/drivers/sbus/char/max1617.h`
- Purpose: register map constants for MAX1617 temperature sensor chips used by BBC envctrl.
- Important symbols: ambient/CPU temperature registers, read/write config and limit register offsets, and `MAX1617_ONESHOT`.
- Dependencies: included by `bbc_envctrl.c`.
- Integration role: keeps hardware register numbers out of control logic.
- Risks: none in isolation; purely definitional.
- Study notes: writeable and readable views of the same logical limits use distinct register numbers.

## `sources/bpf-next/drivers/sbus/char/openprom.c`
- Purpose: miscdevice implementation of `/dev/openprom`, supporting SunOS/Solaris and NetBSD-compatible PROM device-tree access and option/property mutation.
- Important symbols: per-file `DATA` with `current_node`/`lastnode`, helpers `copyin/copyout/getstrings`, SunOS handlers (`opromgetprop`, `opromnxtprop`, `opromsetopt`, `opromnext`, etc.), BSD handlers (`opiocget`, `opiocnextprop`, `opiocset`, `opiocgetnext`), and dispatcher `openprom_ioctl()`.
- Dependencies: OF/property APIs, PROM/OpenPROM UAPI structs and ioctl numbers, miscdevice layer, optional PCI-to-OF-node translation under `CONFIG_PCI`.
- Integration role: compatibility bridge from legacy userspace tools to the kernel device tree and options node.
- Risks: property mutation is allowed for writable opens; many operations depend on userspace-supplied buffer sizes and embedded pointers, so copy helpers are central; node lifetime/refcount handling is light and based on stored pointers/phandles; only SunOS-style ioctls are supported in compat mode.
- Study notes: `options_node` is looked up once at init as the `/options` child of the root; SunOS-style `OPROMNEXT` treats phandle 0 specially as “sibling of root”.

## `sources/bpf-next/drivers/sbus/char/oradax.c`
- Purpose: transport driver for Oracle’s Data Analytics Accelerator, exposing a character device that accepts CCB arrays or immediate commands, maps completion areas, pins user pages, and submits work to hypervisor DAX APIs.
- Important symbols/configuration: DAX opcode/address-type constants, CCB/CCA layouts (`struct dax_ccb`, `struct dax_cca`), per-open context `struct dax_ctx`, module param `dax_debug`, attach/detach routines, and file ops `open/read/write/mmap/release`.
- Core behavior: `dax_open()` allocates kernel CCB buffer and completion area; `dax_write()` distinguishes CCB execution from immediate `CCB_KILL/INFO/DEQUEUE`; `dax_ccb_exec()` copies user CCBs, validates fields, assigns real completion addresses, pins virtual-address pages, submits via `sun4v_ccb_submit()`, and reports partial acceptance.
- Dependencies: SPARC hypervisor interfaces (`sun4v_*`), machine description APIs, page-pinning MM APIs, char device core, and `<asm/oradax.h>` UAPI/contracts.
- Integration role: thin kernel mediation layer between userspace library code and hypervisor/coproc queueing semantics; most operation semantics live in user-provided CCB contents.
- Risks: strong single-thread ownership model (`owner` and `client`) with `-EUSERS` enforcement; page pinning/unpinning correctness is critical; CCB submission can be partial and relies on userspace to resubmit remainder; long CCBs consume two slots in preprocessing/locking loops.
- Study notes: completion area is user-mapped read-only, while actual CCB buffers stay kernel-private after copy-in; real address types are forbidden in user input and rewritten by the driver.

## `sources/bpf-next/drivers/sbus/char/uctrl.c`
- Purpose: Tadpole TS102 microcontroller interface driver exposing a minimal miscdevice and internal transaction machinery for status queries.
- Important symbols: register layouts `struct uctrl_regs`/`ts102_regs`, bit definitions for FIFO/interrupt status, large `enum uctrl_opcode`, `struct uctrl_txn`, `struct uctrl_status`, transaction macros `WRITEUCTLDATA`/`READUCTLDATA`, and query helpers `uctrl_get_event_status()`/`uctrl_get_external_status()`.
- Dependencies: platform OF driver, MMIO via `sbus_readl/sbus_writel`, IRQ registration, miscdevice layer, and SPARC platform headers.
- Integration role: low-level control/status hook for the microcontroller; current user-facing API is almost empty aside from open triggering status refresh.
- Risks: `DEBUG` is hardcoded on, so verbose logging remains compiled in; `uctrl_ioctl()` implements no commands; `global_driver` makes the driver single-instance oriented; busy-wait FIFO polling macros have fixed retry counts and no explicit error return.
- Study notes: the open path just refreshes cached event/external status under `uctrl_mutex`; most of the opcode table is currently unused by exported file operations.
