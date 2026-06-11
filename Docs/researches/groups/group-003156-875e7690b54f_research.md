## `sources/bpf-next/drivers/s390/cio/ccwreq.c`
Purpose: internal CCW request execution engine for `ccw_device` private requests, including path selection, retries, interrupt completion, timeout, and cancel handling.

- Important symbols: `lpm_adjust()` shifts a logical path mask until it intersects available paths; `ccw_request_start()` initializes retry/path state; `ccwreq_do()` issues `cio_start()` / `cio_clear()` and rotates paths; `ccw_request_handler()` maps IRB status to restart/next-path/finish; `ccw_request_timeout()` marks final timeout via `req->drc = -ETIME`.
- Dependencies: `ccw_request` fields in `cdev->private->req`, per-device DMA IRB buffer, low-level CIO ops (`cio_start`, `cio_clear`), sense handling via `ccw_device_accumulate_and_sense()`, driver `uc_handler`, request `filter` and `check` callbacks.
- Integration role: this is the common retry/state layer used by higher-level device state-machine steps such as sense/verify/disband flows declared in `device.h`.
- Risks: callback-driven control flow is subtle; `req->drc` can override later errors except `-ENODEV`; `singlepath` uses a special `0x8080` retry mask trick that is easy to misread; timeout path depends on later clear interrupt to complete unless clear fails immediately.
- Study notes: trace the status lattice `IO_RUNNING/IO_DONE/IO_REJECTED/IO_PATH_ERROR/IO_STATUS_ERROR/IO_KILLED`; watch how `cancel` only changes final `IO_KILLED` handling.

## `sources/bpf-next/drivers/s390/cio/chp.c`
Purpose: channel-path object lifecycle, sysfs exposure, measurement attributes, configure/deconfigure workqueue, and CRW-driven channel-path state changes.

- Important symbols: `struct channel_path` instances are created by `chp_new()`; `chp_get_sch_opm()` derives a subchannel’s operational mask from CHP registration state; `chp_update_desc()` refreshes CHSC-provided descriptors and measurement chars; `chp_cfg_schedule()` queues SCLP configure/deconfigure tasks processed by `cfg_func()`.
- Sysfs/config: attributes include `status`, `configure`, `type`, `cmg`, `shared`, `chid`, `chid_external`, `esc`, `speed_bps`; binary attrs expose measurement blocks and utilization string; `measurement_groups` are attached only when CSS measurement is enabled.
- Dependencies: SCLP (`sclp_chp_read_info`, `sclp_chp_configure`, `sclp_chp_deconfigure`), CHSC helpers (`chsc_determine_fmt*`, `chsc_get_channel_measurement_chars`, `chsc_chp_online/offline/vary`), CSS iteration/work synchronization.
- Integration role: central CHP registry used by subchannel path-mask logic, SEI/CRW handling, and sysfs control of path vary/configure operations.
- Risks: several global maps/cache structures (`chp_cfg_task`, `chp_info`, `chp_info_expires`) rely on correct locking and refresh; `cfg_wait_idle()` can be interrupted; `chpid_to_chp()` assumes a CSS entry exists.
- Study notes: separate “logical online/offline” (`state`) from “configured/standby/reserved” status in SCLP info.

## `sources/bpf-next/drivers/s390/cio/chp.h`
Purpose: CHP public interface and the core `channel_path` data structure.

- Important symbols: status constants `CHP_STATUS_*`, event constants `CHP_ONLINE/OFFLINE/VARY_* /FCES_EVENT`, `struct chp_link` for path+FLA filtering, `struct channel_path` with CHSC descriptor formats and measurement metadata.
- Helpers: `chp_test_bit()` uses big-endian bit numbering; `chpid_to_chp()` indexes `css_by_id(chpid.cssid)->chps[chpid.id]`.
- Dependencies: `chsc.h` for descriptor/measurement types and `css.h` for CSS lookup.
- Integration role: shared contract across CHP management, CHSC event handlers, and subchannel path-event delivery.
- Risks: `css_by_id()` is a dummy single-CSS helper in this subset, so multi-CSSID semantics are intentionally incomplete here.
- Study notes: the header exposes both registration/config APIs and measurement-attribute add/remove hooks used from `chsc.c`.

## `sources/bpf-next/drivers/s390/cio/chsc.c`
Purpose: low-level CHSC command layer plus event processing for channel-subsystem notifications, channel-path updates, measurement support, and miscellaneous facility queries.

- Important symbols: `chsc_error_from_response()` normalizes firmware response codes; `chsc_get_ssd_info()`, `chsc_ssqd()`, `chsc_sadc()`, `chsc_siosl()`, `chsc_pnso()`, `chsc_scud()` are direct request wrappers; `chsc_process_event_information()` loops over Store Event Information records.
- Event handling: NT0 handlers cover link incidents, resource accessibility, AP config change, CHP availability/configuration, SCM notifications, FCES; NT2 handles PCI events via `zpci_event_*`.
- Measurement/facility: `chsc_secm()` enables CSS channel measurement with CUB/ECUB pages; `chsc_get_channel_measurement_chars()` populates per-CHP `cmcb`, `cmg`, `shared`, `extended`, `speed`.
- Dependencies: shared scratch pages `sei_page` and `chsc_page` protected by `chsc_page_lock`; CSS global characteristics `css_general_characteristics` / `css_chsc_characteristics`; CHP/CSS/subchannel walkers.
- Integration role: foundational hardware interface used by CSS discovery, CHP sysfs/state management, CMF enablement, and `/dev/chsc` ioctl helpers.
- Risks: many commands serialize through one global page; callers must respect alignment/size expectations; SEI fallback for unsupported `ntsm` is stateful via static `ntsm_unsupported`.
- Study notes: the `chsc_det_chp_desc` macro generates format-specific descriptor fetchers; resource-accessibility and vary paths converge on subchannel rescans and driver `chp_event` callbacks.

## `sources/bpf-next/drivers/s390/cio/chsc.h`
Purpose: CHSC-visible request/response layout definitions, exported helpers, and CSS characteristic bitfields.

- Important symbols: `struct css_chsc_char` exposes feature bits like `secm`, `scmc`, `scssc`, `pnso`; descriptor structs `channel_path_desc_fmt1/fmt3`; measurement structs `cmg_cmcb`, `cmg_entry`, `cmg_ext_entry`; request blocks for SSQD, SCSSC, SCPD, SDA, SCM info.
- API surface: declarations for SSD/descriptor queries, facility enablement, channel-path online/offline/vary, measurement chars, logging (`chsc_siosl`), SCM info, PNSO, CSSID/IID lookup.
- Dependencies: architecture CHSC/QDIO headers and `chpid.h`; optional SCM support is stubbed out with inline no-op helpers when `CONFIG_SCM_BUS` is disabled.
- Integration role: ABI-ish local contract between callers and CHSC wrapper implementation; structure packing/alignment is hardware-facing.
- Risks: bitfield layout and `__packed __aligned(PAGE_SIZE)` are critical; misuse would corrupt hardware command blocks.
- Study notes: `NR_MEASUREMENT_CHARS` and related structs are shared by both CHP sysfs binary attributes and `chsc_get_channel_measurement_chars()`.

## `sources/bpf-next/drivers/s390/cio/chsc_sch.c`
Purpose: driver for CHSC subchannels and user-facing misc device `/dev/chsc`, including synchronous/asynchronous CHSC submission and ioctl marshalling.

- Important symbols: `chsc_subchannel_driver` binds `SUBCHANNEL_TYPE_CHSC`; `chsc_async()` finds a free enabled CHSC subchannel and interprets CHSC condition codes; `chsc_examine_irb()` maps channel-status bits to Linux errors after async completion.
- User interface: `CHSC_START`, `CHSC_START_SYNC`, info ioctls (`*_CHANNEL_PATH`, `*_CU`, `*_SCH_CU`, `*_CI`, `*_CCL`, `*_CPD`, `*_DCAL`), and one-shot `CHSC_ON_CLOSE_SET/REMOVE`.
- Dependencies: `cio_irb`, CSS driver registration, ISC registration, miscdevice, user-copy helpers, request structs from `asm/chsc.h`.
- Integration role: exposes privileged CHSC operations to userspace while reusing the in-kernel CHSC subchannel transport.
- Risks: single-open gate via `atomic_t chsc_ready_for_use`; `on_close` state is global, mutex-protected, and freed on release regardless of command success; async path depends on request ownership via subchannel private state and `get_device/put_device`.
- Study notes: async CHSC returns `cc==1` as in-progress and manually marks `SCSW_FCTL_START_FUNC` in cached SCSW.

## `sources/bpf-next/drivers/s390/cio/chsc_sch.h`
Purpose: minimal private types for the CHSC subchannel driver.

- Important symbols: `struct chsc_request` contains a completion and returned IRB; `struct chsc_private` holds the currently active request for a CHSC subchannel.
- Dependencies: relies on `struct irb` and completion infrastructure from included kernel headers elsewhere.
- Integration role: shared between CHSC subchannel IRQ, async start, and teardown paths.
- Risks: only one outstanding request per subchannel is representable.
- Study notes: the design intentionally keeps per-subchannel state tiny because most request contents live in caller-allocated page buffers.

## `sources/bpf-next/drivers/s390/cio/cio.c`
Purpose: low-level common I/O primitives for subchannel start/resume/halt/clear/cancel, SCHIB config commit, interrupt dispatch, and console-specific early paths.

- Important symbols: `cio_start_key()` builds ORBs and issues `ssch`; `cio_cancel_halt_clear()` is the staged recovery helper; `cio_commit_config()` loops on `msch/stsch`; `cio_update_schib()` refreshes cached SCHIB; `do_cio_interrupt()` is the global I/O interrupt handler using per-CPU `cio_irb`.
- Transport mode: `cio_tm_start_key()` and `cio_tm_intrg()` provide TCW/transport-mode variants.
- Dependencies: s390 privileged instructions (`ssch`, `hsch`, `csch`, `xsch`, `msch`, `stsch`, `tsch`, `rsch`), `subchannel` state, debug tracing, IRQ setup, optional CCW console support.
- Integration role: foundational execution/config layer beneath device FSMs, internal CCW requests, CHSC subchannels, and console bring-up.
- Risks: many functions update cached `sch->schib.scsw` optimistically; callers must handle async completion and `-EBUSY`; `cio_start_handle_notoper()` mutates `sch->lpm` on not-oper conditions.
- Study notes: distinguish path masks carefully: `pmcw.lpm`, runtime `sch->lpm`, operational mask `opm`, and function input `lpm`.

## `sources/bpf-next/drivers/s390/cio/cio.h`
Purpose: core CIO type definitions and public prototypes.

- Important symbols: hardware-facing `struct pmcw`, `struct schib`, desired-state `struct schib_config`, and runtime `struct subchannel`; `enum sch_todo` defines slow-path priorities.
- API surface: subchannel enable/disable/start/cancel/clear/resume/halt, TM helpers, SCHIB refresh/commit, console helpers, and exported `cio_irb`.
- Dependencies: architecture CIO/FCX/TPI headers and local `chsc.h`.
- Integration role: common header tying CSS, device FSM, and low-level I/O helpers together.
- Risks: packed bitfields mirror hardware layout; incorrect assumptions about endianness or alignment would be dangerous.
- Study notes: `subchannel` carries both hardware snapshot (`schib`) and kernel orchestration state (`driver`, `todo_work`, `config`, `ssd_info`).

## `sources/bpf-next/drivers/s390/cio/cio_debug.h`
Purpose: common debug event interface for CIO code.

- Important symbols: external debug areas `cio_debug_msg_id`, `cio_debug_trace_id`, `cio_debug_crw_id`; macros `CIO_TRACE_EVENT`, `CIO_MSG_EVENT`, `CIO_CRW_EVENT`; helper `CIO_HEX_EVENT()`.
- Dependencies: `asm/debug.h` infrastructure and externally defined `cio_debugfs_dir`.
- Integration role: lightweight tracing/logging used pervasively across CIO/CSS/CHSC/CHP paths.
- Risks: macros assume debug areas are initialized; no null checks here.
- Study notes: debugfs directory support is declared here but created separately in `cio_debugfs.c`.

## `sources/bpf-next/drivers/s390/cio/cio_debugfs.c`
Purpose: creates the top-level CIO debugfs directory.

- Important symbols: global `struct dentry *cio_debugfs_dir`; `cio_debugfs_init()` creates `arch_debugfs_dir/cio`.
- Dependencies: Linux debugfs and `arch_debugfs_dir`.
- Integration role: parent directory for later debugfs nodes such as CRW injection.
- Risks: no error handling beyond returning `0`; code assumes best-effort debugfs setup.
- Study notes: initialization runs at `subsys_initcall`, before `cio_inject_init` uses the directory.

## `sources/bpf-next/drivers/s390/cio/cio_inject.c`
Purpose: debugfs-driven artificial CRW injection mechanism for testing channel-report handling.

- Important symbols: static key `cio_inject_enabled`; single pending injected CRW in `crw_inject_data`; `crw_inject()` queues synthetic data then triggers `crw_handle_channel_report()`; `stcrw_get_injected()` emulates `stcrw` semantics for injected data.
- User interface: debugfs files `enable_inject` and `crw_inject`; the write format is seven hex fields matching CRW components.
- Dependencies: `cio_debugfs_dir`, static keys, `crw_handle_channel_report()`, and architecture `struct crw`.
- Integration role: test hook for CRW handling stack without hardware events.
- Risks: only one injected CRW can be pending; feature silently refuses unless static branch is enabled; parser is strict and returns `-EINVAL` on malformed input.
- Study notes: `crw_inject_write()` fills a real `struct crw`, so downstream handlers see normal CRW contents.

## `sources/bpf-next/drivers/s390/cio/cio_inject.h`
Purpose: optional declarations for CRW injection support.

- Important symbols: guarded by `CONFIG_CIO_INJECT`; exports `cio_inject_enabled` static key declaration and `stcrw_get_injected()`.
- Dependencies: `asm/crw.h` only when config is enabled.
- Integration role: lets lower-level CRW retrieval code consult injected data when the feature is built.
- Risks: no fallback declarations outside `CONFIG_CIO_INJECT`, so callers must also be config-guarded.
- Study notes: header is intentionally narrow; policy and debugfs interface live in `cio_inject.c`.

## `sources/bpf-next/drivers/s390/cio/cmf.c`
Purpose: per-device Channel Measurement Facility support, including basic vs extended measurement blocks, sysfs exposure, enable/disable/reset, and safe copying of hardware-updated counters.

- Important symbols: `struct cmb_operations` abstracts format-specific alloc/set/read/reset logic; `cmbops_basic` uses a global contiguous `struct cmb` array, while `cmbops_extended` uses per-device `struct cmbe` from a slab cache; `enable_cmf()` / `disable_cmf()` manage sysfs and SCHIB measurement settings.
- Measurement semantics: raw hardware times are converted from 128-microsecond units via `time_to_nsec()` / `time_to_avg_nsec()`; average utilization is computed from accumulated connect/pending/disconnect time versus elapsed TOD time.
- Dependencies: device FSM wait states `DEV_STATE_CMFCHANGE` / `DEV_STATE_CMFUPDATE`, `cio_commit_config()`, `ccw_device` private `cmb` data and wait queues, CSS characteristics `ext_mb`.
- Integration role: device-level performance accounting surfaced in `/sys/.../cmf/*` and recoverable across reconnect/resume via `cmf_reenable()` / `cmf_reactivate()`.
- Risks: copying live measurement blocks can return `-EBUSY` if start is in progress; global basic-mode memory sizing is boot/module-parameter driven; enabling CMF takes an extra device reference that must unwind on failure.
- Study notes: `format` autodetect chooses extended blocks only if `css_general_characteristics.ext_mb` is present.

## `sources/bpf-next/drivers/s390/cio/crw.c`
Purpose: central channel-report-word registration and collection thread.

- Important symbols: handler table `crw_handlers[NR_RSCS]`; `crw_register_handler()` / `crw_unregister_handler()`; `crw_collect_info()` kernel thread waits on `crw_nr_req`, repeatedly issues `stcrw()`, handles overflow, and dispatches by reporting source.
- Chaining: supports up to two chained CRWs in normal flow; logs warnings if more appear.
- Dependencies: `stcrw`, machine-check control register bit enablement, kernel thread/wait queue primitives.
- Integration role: feeds CSS, CHSC, and CHP CRW handlers registered elsewhere in this subset.
- Risks: overflow causes blanket callbacks with `overflow=1`; handler dispatch is serialized by `crw_handler_mutex`; repeated signals during wait adjust `crw_nr_req`.
- Study notes: `crw_wait_for_channel_report()` is a synchronous barrier used by higher-level settle logic.

## `sources/bpf-next/drivers/s390/cio/css.c`
Purpose: channel-subsystem bus implementation, subchannel discovery/registration, slow-path evaluation, CSS device setup, DMA pool support, and CRW-driven subchannel reevaluation.

- Important symbols: `for_each_subchannel_staged()` efficiently visits registered and unknown subchannels; `css_alloc_subchannel()` / `css_register_subchannel()` construct `struct subchannel`; slow-path machinery uses `slow_subchannel_set`, `slow_path_work`, `css_schedule_eval*()`, and `css_complete_work()`.
- CSS objects: `setup_css()` registers `cssX` devices, optional `real_cssid`, `rescan`, and `cm_enable`; also creates a per-CSS pseudo subchannel named `defunct` for orphaned devices.
- Dependencies: CHSC initialization/characteristics, CRW registration, device core bus registration, idset helpers, DMA coherent pool helpers, reboot notifier, I/O subchannel driver init.
- Integration role: root orchestration layer beneath subchannel devices and the ccw bus; all later I/O device handling hangs off this bus.
- Risks: `css_by_id()` and `for_each_css` are hardcoded for a single CSS in this subset; evaluation decisions split between fast interrupt context and deferred work; pseudo subchannel ownership changes matter for orphan handling.
- Study notes: `css_process_crw()` only updates SSD info immediately for `CRW_ERC_PMOD`; otherwise it schedules general subchannel evaluation.

## `sources/bpf-next/drivers/s390/cio/css.h`
Purpose: CSS public definitions for path grouping, evaluation conditions, driver interface, and `channel_subsystem` structure.

- Important symbols: path-grouping constants, `struct pgid`, `struct css_driver` callbacks (`irq`, `chp_event`, `sch_event`, `probe`, `remove`, `shutdown`, `settle`), `struct channel_subsystem` with CHP table and measurement CUB/ECUB pointers.
- Helpers: `css_by_id()` and `for_each_css` are documented as dummy single-CSS implementations; declarations for slow-path scheduling and workqueue `cio_work_q`.
- Dependencies: local `cio.h` and architecture channel headers.
- Integration role: contract between CSS core and subchannel-type drivers like I/O and CHSC.
- Risks: the single-CSS helper abstraction is intentionally incomplete; callers should not assume broader CSS indexing from this subset.
- Study notes: `CSS_NUM_CUB_PAGES`/`CSS_NUM_ECUB_PAGES` define memory shape later consumed by `chsc_secm()` and CHP measurement reads.

## `sources/bpf-next/drivers/s390/cio/device.c`
Purpose: ccw bus implementation and I/O subchannel driver, covering ccw device creation/registration, online/offline transitions, subchannel event handling, path events, recovery, and orphan migration.

- Important symbols: `io_subchannel_driver` binds `SUBCHANNEL_TYPE_IO`; `ccw_device_set_online()` / `ccw_device_set_offline()` wrap driver hooks plus FSM transitions; `io_subchannel_sch_event()` computes actions like attach, reprobe, disconnect, unregister, or orphan; `ccw_device_sched_todo()` and `ccw_device_todo()` defer register/rebind/unregister/CMF work.
- Sysfs/user surface: ccw device attrs `devtype`, `cutype`, `modalias`, `online`, `cmb_enable`, `availability`; I/O subchannel attrs `logging` and `vpm`.
- Dependencies: device FSM helpers from `device.h`, CHSC logging (`chsc_siosl`), CMF helpers, CSS slow path, path-event delivery from CHP/CHSC, coherent DMA pools for `ccw_device_private->dma_area`.
- Integration role: this is the main glue between subchannel hardware objects and Linux ccw drivers.
- Risks: many paths synchronize across device lock, subchannel lock, reg mutex, and workqueue state; online/offline conflicts are gated only by `private->onoff` and pending-work checks; moving devices between real and pseudo subchannels changes parent references and subchannel enable state.
- Study notes: distinguish subchannel lifetime from ccw-device lifetime; a subchannel can survive while its `ccw_device` is orphaned, detached, reattached, or reprobed.

## `sources/bpf-next/drivers/s390/cio/device.h`
Purpose: device-state-machine declarations and shared device-layer interfaces.

- Important symbols: `enum dev_state` and `enum dev_event`; `dev_fsm_event()` dispatches through `dev_jumptable` and updates IRQ stats based on state; `dev_fsm_final_state()` defines the stable states used by many waits.
- API surface: recognition/online/offline/sense/verify/disband/STLCK helpers, internal request hooks, timeout/recovery hooks, CMF retry helpers, and `dev_attr_cmb_enable`.
- Dependencies: `io_sch.h` and `asm/ccwdev.h`; relies on fields in `ccw_device_private` referenced throughout implementation files.
- Integration role: shared contract between ccw bus code, CMF, and state-machine-specific implementation units not shown here.
- Risks: state/event tables are external and correctness depends on matching these enums exactly.
- Study notes: `DEV_STATE_CMFCHANGE` and `DEV_STATE_CMFUPDATE` explain the wait/retry logic in `cmf.c`; internal CCW request APIs here map directly to `ccwreq.c`.
