## `sources/bpf-next/drivers/s390/char/hmcdrv_ftp.c`
- Purpose: front-end for HMC drive FTP commands; parses textual commands, selects machine-specific transport (`diag_ftp_*` on z/VM, `sclp_ftp_*` on LPAR/KVM), and routes transfers through `hmcdrv_cache_cmd()`.
- Important symbols: `struct hmcdrv_ftp_ops`, `hmcdrv_ftp_cmd_getid()` CRC16-based command dispatch table, `hmcdrv_ftp_parse()`, `hmcdrv_ftp_do()`, `hmcdrv_ftp_startup()/shutdown()`, `hmcdrv_ftp_probe()`, `hmcdrv_ftp_cmd()`.
- Dependencies/integration: depends on `hmcdrv_ftp.h` command ABI, `hmcdrv_cache.h` for cached transfer execution, `sclp_ftp.h` / `diag_ftp.h` backends, and `machine_is_vm/lpar/kvm()` for backend selection.
- Risks: command lookup relies on fixed CRC/table ordering and a prime-sized table; parser edits the input buffer in place and accepts the remainder of the line as filename; `shutdown()` blindly decrements `hmcdrv_ftp_refcnt`; user-supplied `len` drives page-order allocation in `hmcdrv_ftp_cmd()`.
- Study notes: probe path issues a `NOOP` transfer with an empty filename to detect service availability; read-style commands copy kernel buffer to user, write-style commands copy from user first.

## `sources/bpf-next/drivers/s390/char/hmcdrv_ftp.h`
- Purpose: public interface for HMC drive FTP services.
- Important symbols: `HMCDRV_FTP_FIDENT_MAX`, `enum hmcdrv_ftp_cmdid`, and `struct hmcdrv_ftp_cmdspec` carrying command id, offset, filename, aligned kernel buffer, and transfer length.
- Dependencies/integration: shared by `hmcdrv_ftp.c` and transport backends such as `sclp_ftp.c`; prototypes expose startup/probe/do/cmd entry points.
- Risks/study notes: header documents filename as ASCII and buffer as kernel-space/4K-aligned, but length/path validation is implemented in callers/backend code rather than enforced here.

## `sources/bpf-next/drivers/s390/char/hmcdrv_mod.c`
- Purpose: module init/exit wrapper for HMC drive DVD access.
- Important symbols/config: module param `cachesize` defaulting to `HMCDRV_CACHE_SIZE_DFLT`; `hmcdrv_mod_init()` probes FTP service, starts cache, then initializes device node; `hmcdrv_mod_exit()` tears down device then cache.
- Dependencies/integration: ties together `hmcdrv_ftp_probe()`, `hmcdrv_cache_startup()/shutdown()`, and `hmcdrv_dev_init()/exit()`.
- Risks/study notes: init error handling is linear and only unwinds cache after device-init failure; probe is intentionally run before cache startup.

## `sources/bpf-next/drivers/s390/char/keyboard.c`
- Purpose: s390 EBCDIC keyboard translation/state engine plus VT-style ioctls for keymaps, function strings, and diacritic tables.
- Important symbols: `kbd_alloc()/kbd_free()`, `kbd_ascebc()`, dead-key flow via `handle_diacr()`, dispatch table `k_handler[]`, `kbd_keycode()`, and ioctl helpers `do_kdsk_ioctl()` / `do_kdgkb_ioctl()` / `kbd_ioctl()`.
- Dependencies/integration: consumes default maps/tables declared in `keyboard.h` externs; emits data through `kbd_put_queue()` / `kbd_puts_queue()` into a `tty_port`; uses console keyboard types/macros from Linux kbd headers.
- Risks: `kbd_keycode()` indexes hard-coded map slots (`0/1/4/5`) and assumes they exist; permission test in `kbd_ioctl()` is marked racy; ioctl paths mutate per-instance maps/tables and must preserve capability checks around `K_SAK`.
- Study notes: ASCII/EBCDIC translation is derived from current keymaps, not static tables; Unicode keys below `0xf0` are pushed as UTF-8, while Latin/dead/spec keys go through handler dispatch.

## `sources/bpf-next/drivers/s390/char/keyboard.h`
- Purpose: local API and per-keyboard state definition for the s390 keyboard layer.
- Important symbols: `struct kbd_data` (port, keymaps, function strings, handler table, accent table, pending diacritic/sysrq), `NR_FN_HANDLER`, helper inlines `kbd_put_queue()` and `kbd_puts_queue()`.
- Dependencies/integration: imports tty/keyboard headers and exposes extern defaults (`ebc_key_maps`, `ebc_func_table`, `ebc_accent_table`, etc.) that `keyboard.c` clones into instance-local state.
- Risks/study notes: helpers push flip-buffer contents immediately on every call, so high-frequency use depends on tty buffering behavior; header explicitly notes the `key_maps` layout is non-obvious.

## `sources/bpf-next/drivers/s390/char/monreader.c`
- Purpose: misc character driver that connects to z/VM `*MONITOR` via IUCV and streams monitor records out of a DCSS segment.
- Important symbols/config: `MON_MSGLIM` fixed queue depth, `struct mon_msg`/`mon_private`, DCSS selection via module param `mondcss`, IUCV callbacks (`mon_iucv_*`), and file ops `mon_open/read/poll/release`.
- Dependencies/integration: requires `machine_is_vm()`, IUCV transport, external memory/DCSS helpers (`segment_type/load/unload`), and EBCDIC conversion for service connect data.
- Risks: single-open enforcement via `MON_IN_USE`; queue overflow turns into `-EOVERFLOW` on next read after reply bookkeeping; monitor record parsing trusts DCSS layout after `mon_check_mca()` bounds tests and reads through `__va()` of shared memory addresses.
- Study notes: reads first return the 12-byte monitor control element, then payload records; successful completion requires replying to each IUCV message with `iucv_message_reply()`.

## `sources/bpf-next/drivers/s390/char/monwriter.c`
- Purpose: misc character driver for writing APPLDATA monitor records to z/VM.
- Important symbols/config: `MONWRITE_MAX_DATALEN`, global `mon_max_bufs`, per-open `struct mon_private`, buffered records `struct mon_buf`, and the header/data state machine in `monwrite_write()`.
- Dependencies/integration: uses `asm/appldata.h` `appldata_asm()` and `asm/monwriter.h` record header definitions; exposed as misc device `monwriter`.
- Risks: `mon_buf_count` is global and not protected by a global lock across file instances; partial writes are stateful and errors reset parsing state; close path auto-stops interval records by issuing `APPLDATA_STOP_REC`.
- Study notes: non-event records are retained in a per-file list so later STOP requests can match on header identity; generated event records are emitted immediately and then freed.

## `sources/bpf-next/drivers/s390/char/raw3270.c`
- Purpose: core 3270 device layer managing ccw-backed terminals, request queues, view activation, device sizing, sysfs attributes, notifier hooks, and console bootstrap.
- Important symbols: `struct raw3270`, state machine (`RAW3270_STATE_*`), flags (`14BITADDR`, `BUSY`, `CONSOLE`), request helpers (`raw3270_request_*`), interrupt handler `raw3270_irq()`, init/reset/read-partition flow, and view lifecycle APIs.
- Dependencies/integration: built on `ccw_device`, `diag8c/diag210`, EBCDIC tables, workqueues, and the public contracts in `raw3270.h`; consumers register views/notifiers and submit `raw3270_request`s.
- Risks: concurrency spans global mutex plus per-ccw spinlocks and per-view refcounts; request completion path uses queued callback-driven ownership; device sizing differs between VM fast-path and non-VM structured-field probing, with fallback defaults on older or erroring hardware.
- Study notes: device initialization is special-cased for early console use; resize events are deferred to workqueue context and then used to reactivate a working view.

## `sources/bpf-next/drivers/s390/char/raw3270.h`
- Purpose: public API and data structures for the raw3270 core.
- Important symbols: `struct raw3270_request`, `struct raw3270_fn` view callbacks, `struct raw3270_view`, request/view lifecycle APIs, notifier API, and reference-count helpers `raw3270_get_view()` / `raw3270_put_view()`.
- Dependencies/integration: imports UAPI raw3270 definitions plus IDAL/ioctl support; used by raw3270 clients implementing concrete views.
- Risks/study notes: callback signatures define the contract for activation/deactivation/resize/interrupt handling; `raw3270_request_final()` simply tests list emptiness, so callers treat queue membership as request liveness.

## `sources/bpf-next/drivers/s390/char/sclp.c`
- Purpose: central SCLP request engine: request queueing, interrupt/timer handling, event dispatch, listener registration, mask negotiation, console tuning sysfs, and activation/deactivation state.
- Important symbols: global states (`sclp_running_state`, `sclp_reading_state`, `sclp_activation_state`, `sclp_mask_state`), queue timers, `sclp_add_request()`, `sclp_process_queue()`, `sclp_interrupt_handler()`, `sclp_register()/unregister()`, `sclp_init_mask()`, and `sclp_sync_wait()`.
- Dependencies/integration: everything above SCLP uses this core via `struct sclp_req` and `struct sclp_register`; relies on external IRQ registration, service-call instruction wrapper from `sclp.h`, and platform driver/sysfs scaffolding.
- Risks: many paths depend on subtle state transitions under `sclp_lock`; request timeouts can force queue restart or mark queued requests timed out; callbacks run outside the spinlock, so higher layers must manage their own serialization; trace/debug code is dense but operationally important.
- Study notes: read-event requests are synthesized internally and inserted at queue head when hardware signals pending events; mask negotiation can fall back to 4-byte compatibility mode elsewhere in the stack.

## `sources/bpf-next/drivers/s390/char/sclp.h`
- Purpose: shared SCLP core header defining command words, event masks, SCCB helpers, request/listener structures, feature macros, and service-call/translation helpers.
- Important symbols: `SCLP_CMDW_*`, `EVTYP_*` and `*_MASK`, `struct init_sccb`, `struct read_*_sccb`, `struct sclp_req`, `struct sclp_register`, `sclp_service_call()`, and mask getter/setter helpers.
- Dependencies/integration: included by nearly every SCLP-related driver in this subset; bridges Linux code to `asm/sclp.h`/machine helpers.
- Risks/study notes: mask encoding is generic and length-dependent; several capability macros read `sclp.facilities`, so early/core init ordering matters; `sclp_service_call()` maps condition codes and exception table results into Linux errno-style returns.

## `sources/bpf-next/drivers/s390/char/sclp_ap.c`
- Purpose: thin wrappers for AP adapter configure/deconfigure SCLP commands.
- Important symbols: private SCCB `struct ap_cfg_sccb`, `do_ap_configure()`, exported `sclp_ap_configure()` / `sclp_ap_deconfigure()`.
- Dependencies/integration: depends on `SCLP_HAS_AP_RECONFIG` facility bit and `sclp_sync_request()` from `sclp_cmd.c`.
- Risks/study notes: only accepts a handful of response codes as success; command encodes `apid` in bits 8..15 and allocates a DMA page per request.

## `sources/bpf-next/drivers/s390/char/sclp_cmd.c`
- Purpose: synchronous command helpers layered on top of the SCLP queue for CPU/core, channel-path, and related information/configuration operations.
- Important symbols: `sclp_sync_request_timeout()`, completion callback, `_sclp_get_core_info()`, `sclp_core_configure()/deconfigure()`, `sclp_chp_configure()/deconfigure()/read_info()`.
- Dependencies/integration: relies on `sclp_add_request()` core queueing and facility macros such as `SCLP_HAS_CPU_INFO`, `SCLP_HAS_CPU_RECONFIG`, `SCLP_HAS_CHP_INFO`.
- Risks: sync requests allocate transient `struct sclp_req` objects and wait uninterruptibly on completion; response-code validation is per-command and converts unexpected codes to `-EIO`.
- Study notes: `_sclp_get_core_info()` chooses extended SCCB size when facility 140 is present, then uses `sclp_fill_core_info()` from `sclp.h`.

## `sources/bpf-next/drivers/s390/char/sclp_con.c`
- Purpose: SCLP line-mode console backend for printk/console output buffering and flush-on-panic/reboot behavior.
- Important symbols/config: page pool `sclp_con_pages`, output queue `sclp_con_outqueue`, current buffer `sclp_conbuf`, `sclp_console_write()`, `sclp_conbuf_emit()`, timer-based delayed flush, and console registration in `sclp_console_init()`.
- Dependencies/integration: built on `sclp_rw.c` buffer formatting/emission, `sclp_sync_wait()`, and `sclp_tty_driver` for console-device association.
- Risks: buffering policy can drop old buffers if `sclp_console_drop` is enabled; writes spin until a page becomes available unless dropping succeeds; panic notifier avoids taking the spinlock if already locked to reduce deadlock risk.
- Study notes: output buffers are pages transformed into `struct sclp_buffer`; timer flushes after 100ms if a newline has not already finalized and emitted the buffer.

## `sources/bpf-next/drivers/s390/char/sclp_config.c`
- Purpose: handles configuration-management SCLP events and exposes “Open for Business” event injection through sysfs.
- Important symbols: worker items for CPU change and CPU capability change, receiver `sclp_conf_receiver_fn()`, `sclp_ofb_send_req()`, binary sysfs file `event_data` under `/sys/firmware/ofb`.
- Dependencies/integration: registers for `EVTYP_CONFMGMDATA`; schedules `smp_rescan_cpus(false)` or CPU-device `KOBJ_CHANGE` events; uses `sclp_sync_request()` for OFB send.
- Risks/study notes: outbound OFB requests are serialized with a private mutex; code warns if the SCLP receiver mask does not indicate ability to receive the event type, but still attempts the send.

## `sources/bpf-next/drivers/s390/char/sclp_cpi_sys.c`
- Purpose: sysfs and exported helper for SCLP control-program identification (CPI) data submission.
- Important symbols: fixed-width CPI fields (`system_name`, `sysplex_name`, `system_type`, `system_level`), `cpi_prepare_req()`, `cpi_req()`, input validators `check_string()` / `set_string()`, and exported `sclp_cpi_set_data()`.
- Dependencies/integration: transiently registers `sclp_cpi_event` for `EVTYP_CTLPROGIDENT_MASK`, builds an SCCB on a DMA page, and sends via `sclp_add_request()`.
- Risks: every `set` operation registers/unregisters the listener around a single request; string validation only permits alnum plus `$@# ` and max 8 chars; request completion success still requires response code `0x0020`.
- Study notes: sysfs writes update cached fields first, then `set` triggers transmission; the exported helper combines validation, state update, and send under one mutex.

## `sources/bpf-next/drivers/s390/char/sclp_cpi_sys.h`
- Purpose: small exported interface for CPI submission.
- Important symbols: `sclp_cpi_set_data(const char *system, const char *sysplex, const char *type, u64 level)`.
- Dependencies/integration: lets other kernel code trigger the same CPI request path as sysfs.
- Risks/study notes: no extra ABI beyond the single helper; semantics come entirely from the `.c` file.

## `sources/bpf-next/drivers/s390/char/sclp_ctl.c`
- Purpose: misc ioctl interface exposing a restricted set of raw SCLP SCCB commands to user space.
- Important symbols: whitelist `sclp_ctl_sccb_wlist`, `sclp_ctl_ioctl_sccb()`, `SCLP_CTL_SCCB` dispatch in `sclp_ctl_ioctl()`, builtin misc device `sclp`.
- Dependencies/integration: uses `asm/sclp_ctl.h` user ABI, copies a PAGE_SIZE SCCB image from user space, executes it through `sclp_sync_request()`, and copies back the response.
- Risks: only two command words are allowed; SCCB length must be present in the copied prefix and at least 8 bytes; user pointer is carried as `u64` and cast back with `u64_to_uptr()`.
- Study notes: the interface is synchronous and page-bounded, not a generic arbitrary-length SCCB transport.

## `sources/bpf-next/drivers/s390/char/sclp_diag.h`
- Purpose: structure and constant definitions for SCLP Diagnostic Test FTP event type 7.
- Important symbols: `SCLP_DIAG_FTP_*` result/load flags, route/PCX constants, `SCLP_DIAG_FTP_EVBUF_LEN`, and packed structs `sclp_diag_ftp`, `sclp_diag_evbuf`, `sclp_diag_sccb`.
- Dependencies/integration: used by `sclp_ftp.c` to build and parse FTP event buffers.
- Risks/study notes: filename field is a fixed 256-byte packed array even though higher-level HMC code limits filenames to `HMCDRV_FTP_FIDENT_MAX`; semantics of `ldflg` drive errno mapping in the transport layer.

## `sources/bpf-next/drivers/s390/char/sclp_early.c`
- Purpose: early boot SCLP feature discovery and console capability detection, plus IPL information capture.
- Important symbols: global exported `struct sclp_info sclp`, cached `sclp_ipl_info`, `sclp_early_facilities_detect()`, `sclp_early_get_core_info()`, `sclp_early_detect()`, `sclp_early_adjust_va()`.
- Dependencies/integration: consumes `sclp_early_get_info()` and early command helpers from `sclp_early_core.c`; populates facility bits later consumed by runtime SCLP and hotplug code.
- Risks: many fields are conditional on offsets/facility bytes being present in the returned SCCB; console detection only checks mask capabilities after temporarily disabling event notifications.
- Study notes: boot CPU feature flags are derived by scanning the core list for `stap()`’s core ID, not assumed globally.

## `sources/bpf-next/drivers/s390/char/sclp_early_core.c`
- Purpose: lowest-level early SCLP implementation for pre-init commands, early printk, early SCP info retrieval, and storage-layout discovery.
- Important symbols: preserved early buffer `sclp_early_sccb`, `sclp_early_cmd()`, `sclp_early_wait_irq()`, early console printers (`sclp_early_print_lm()` / `_vt220()`), `sclp_early_set_event_mask()`, `sclp_early_read_info()`, and storage-info walk `sclp_early_read_storage_info()`.
- Dependencies/integration: operates before the full SCLP core is initialized; uses lowcore/PSW/ctlreg manipulation directly and later seeds global state used by `sclp_early.c`.
- Risks: tight assumptions about page alignment, sub-2G buffers, and exclusive control of service-signal interrupts; early print paths ignore most failures by design.
- Study notes: compatibility fallback for 4-byte event masks is handled here first; storage-info enumeration may clear `physmem_info.range_count` on failure after partial progress.

## `sources/bpf-next/drivers/s390/char/sclp_ftp.c`
- Purpose: LPAR/KVM-side HMC FTP transport implemented over SCLP diagnostic-test event type 7.
- Important symbols: global completions `sclp_ftp_rx_complete`, async rx state (`sclp_ftp_ldflg`, `sclp_ftp_fsize`, `sclp_ftp_length`), tx/rx callbacks, `sclp_ftp_et7()`, exported `sclp_ftp_cmd()`, and listener `sclp_ftp_event`.
- Dependencies/integration: consumes `hmcdrv_ftp_cmdspec`, `sclp_diag.h` structures/constants, and the SCLP core registration/request APIs; selected by `hmcdrv_ftp_startup()` on non-VM systems.
- Risks: explicitly non-reentrant and relies on caller-side exclusion; transmit completion only means request acceptance, while actual transfer completion comes from a later ET7 receive event; response mapping collapses many failures to `-EIO`.
- Study notes: request buffer addresses are passed as physical addresses with `_ASCE_REAL_SPACE`; filename copy uses `strscpy()` and rejects overlong identifiers.

## `sources/bpf-next/drivers/s390/char/sclp_ftp.h`
- Purpose: private API for the SCLP FTP backend.
- Important symbols: `sclp_ftp_startup()`, `sclp_ftp_shutdown()`, `sclp_ftp_cmd()`.
- Dependencies/integration: depends on `hmcdrv_ftp.h` command spec; comment explicitly states calls are not reentrant.
- Risks/study notes: exclusivity is contractual, not enforced in this layer.

## `sources/bpf-next/drivers/s390/char/sclp_mem.c`
- Purpose: firmware-backed memory hotplug/deconfigure support using SCLP storage assignment commands and a `/sys/firmware/memory/memoryN/` object model.
- Important symbols: storage command words, `struct memory_increment`, `struct sclp_mem`, `sclp_assign_storage()/unassign_storage()/attach_storage()`, `sclp_mem_change_state()`, sysfs attrs `config` and `memmap_on_memory`, and boot-time inventory `sclp_setup_memory()`.
- Dependencies/integration: uses `sclp_sync_request_timeout()`, memory hotplug core (`__add_memory`, `__remove_memory`, `find_memory_block`, `memory_block_size_bytes`), storage-key init, and global facility data in `sclp`.
- Risks: state spans firmware-assigned increments, sysfs config flags, and Linux memory-block state; add/remove paths must hold device-hotplug locking and coordinate with CMMA/KASAN/memmap-on-memory details; attach logic may deconfigure assigned storage on newly attached storage IDs.
- Study notes: standby increments are merged/aligned to memory-block boundaries before sysfs objects are created; configured memory is mirrored into sysfs at init using `for_each_memory_block()`.

## `sources/bpf-next/drivers/s390/char/sclp_ocf.c`
- Purpose: receives OCF events and exposes current HMC network and CPC image name via sysfs.
- Important symbols: cached fields `hmc_network` and EBCDIC `cpc_name`, receiver `sclp_ocf_handler()`, exported `sclp_ocf_cpc_name_copy()`, and sysfs attrs `cpc_name` / `hmc_network`.
- Dependencies/integration: uses generic GDS vector/subvector walkers from `sclp.h` and registers for `EVTYP_OCF_MASK`.
- Risks: parsing assumes a specific nested vector layout (`0x9f00` -> `0x9f22` -> `0x81` -> subvectors `1`/`2`); updates are lock-protected but event-driven, so sysfs may expose stale values until the first event arrives.
- Study notes: sysfs emits `KOBJ_CHANGE` on updates via a work item rather than directly in interrupt/event context.

## `sources/bpf-next/drivers/s390/char/sclp_pci.c`
- Purpose: SCLP helpers for PCI adapter configure/deconfigure and error-report submission.
- Important symbols: `do_pci_configure()`, exported `sclp_pci_configure()/deconfigure()`, report validator `sclp_pci_check_report()`, and `sclp_pci_report()`.
- Dependencies/integration: gated by `SCLP_HAS_PCI_RECONFIG`; uses `struct err_notify_sccb` / report header types from `asm/sclp.h`; temporarily registers `sclp_pci_event` for `EVTYP_ERRNOTIFY_MASK`.
- Risks: `sclp_pci_report()` serializes globally with `sclp_pci_mutex`; report length/version/action are validated before send, but payload semantics are opaque to this code; response handling again reduces unexpected codes to `-EIO`.
- Study notes: error reports are synchronous from caller perspective but implemented via normal SCLP queued request plus completion wait.

## `sources/bpf-next/drivers/s390/char/sclp_quiesce.c`
- Purpose: reacts to SCLP quiesce events by wiring machine restart/halt/poweroff handlers to a PSW-based stop path and triggering `ctrl_alt_del()`.
- Important symbols: `do_machine_quiesce()`, `sclp_quiesce_handler()`, `sclp_quiesce_event`.
- Dependencies/integration: registers for `EVTYP_SIGQUIESCE_MASK`; uses architecture shutdown hooks `_machine_restart`, `_machine_halt`, `_machine_power_off`.
- Risks/study notes: the response is intentionally drastic and global; the handler repoints machine-operation callbacks before invoking the normal ctrl-alt-del shutdown path.

## `sources/bpf-next/drivers/s390/char/sclp_rw.c`
- Purpose: shared formatter/emitter for SCLP line-mode message buffers.
- Important symbols: `sclp_make_buffer()/sclp_unmake_buffer()`, message assembly helpers `sclp_initialize_mto()` / `sclp_finalize_mto()`, `sclp_write()`, `sclp_emit_buffer()`, and completion callback `sclp_writedata_callback()`.
- Dependencies/integration: used by `sclp_con.c` and likely tty paths; relies on `sclp_register()` for `EVTYP_MSG_MASK` and the core request queue for `WRITE_EVENT_DATA`.
- Risks: output formatting expands escapes manually and only partially models terminal semantics (`\r`/`\b`/`\t` caveats are documented); failed sends may retry only once and may compact processed event buffers before requeueing.
- Study notes: buffer metadata lives at the end of the same page as the SCCB payload, maximizing available SCCB space while keeping one-page ownership.

## `sources/bpf-next/drivers/s390/char/sclp_rw.h`
- Purpose: data structure definitions and API for SCLP line-mode read/write buffering.
- Important symbols: packed console message structs (`mto`, `go`, `mdb`, `msg_buf`), `struct sclp_buffer`, `NR_EMPTY_MSG_PER_SCCB`, and the buffer manipulation/emission prototypes.
- Dependencies/integration: consumed by `sclp_rw.c` and console/tty front-ends.
- Risks/study notes: `struct sclp_buffer` embeds a `struct sclp_req`, so buffer lifetime must outlive asynchronous request completion.

## `sources/bpf-next/drivers/s390/char/sclp_sd.c`
- Purpose: Store Data support with asynchronous event matching and sysfs exposure of retrievable data entities.
- Important symbols: `struct sclp_sd_evbuf`, `struct sclp_sd_listener`, `struct sclp_sd_file`, event listener queue, `sclp_sd_sync()`, `sclp_sd_store_data()`, and sysfs object creation under `/sys/firmware/sclp_sd/`.
- Dependencies/integration: registers for `EVTYP_STORE_DATA_MASK`, uses `sclp_sync_request()`, `base_asce_alloc()/free()` for translation tables, async work for background reloads, and vmalloc/vfree for potentially multi-page results.
- Risks: store-data flow is two-stage (size query then data retrieval) and may need explicit HALT on interruption/timeout to avoid leaking active firmware-side transfers; listener matching uses SCCB physical address as event id.
- Study notes: current init path creates only the `config` entity (`SD_DI_CONFIG`); binary `data` reads are snapshot reads protected by a mutex, and `reload` triggers a fresh fetch plus `KOBJ_CHANGE`.

## `sources/bpf-next/drivers/s390/char/sclp_sdias.c`
- Purpose: SCLP “store data in absolute storage” support, primarily for dump/HSA retrieval.
- Important symbols: global DMA SCCB `sclp_sdias_sccb`, completions `evbuf_accepted`/`evbuf_done`, `sdias_sclp_send()`, exported `sclp_sdias_blk_count()` / `sclp_sdias_copy()`, and sync/async init probes.
- Dependencies/integration: uses `sclp_register()` with either send-only or send+receive mode depending on platform behavior, and checks dump-IPL state via `is_ipl_type_dump()`.
- Risks: retries are manual (`SDIAS_RETRIES` * 500ms); sync vs async mode selection is runtime-detected; code is globally serialized by `sdias_mutex` and backed by a single shared SCCB.
- Study notes: event id is hard-coded to `4712`; copy requests pass absolute destination addresses and 4K block counts to firmware.

## `sources/bpf-next/drivers/s390/char/sclp_sdias.h`
- Purpose: local protocol definitions for SCLP SDIAS requests and responses.
- Important symbols: event qualifiers (`SDIAS_EQ_*`), data id and address-size constants, event-status codes, and packed structs `sdias_evbuf` / `sdias_sccb`.
- Dependencies/integration: used exclusively by `sclp_sdias.c`.
- Risks/study notes: event-status codes encode partial/no-data conditions that the `.c` file maps into success-or-`-EIO` behavior.
