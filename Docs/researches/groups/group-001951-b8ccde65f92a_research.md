## `sources/bpf-next/drivers/iio/industrialio-backend.c`
- Purpose: generic frontend/backend aggregation layer for IIO devices, where a frontend owns userspace/IIO exposure and delegates hardware-specific operations to registered backend providers.
- Important symbols: `struct iio_backend`, global `iio_back_list` plus `iio_back_lock`, op-dispatch macros `iio_backend_op_call()` / `_ptr_` / `_void_`, registration/get APIs `devm_iio_backend_register()`, `devm_iio_backend_get()`, `devm_iio_backend_fwnode_get()`, and many exported wrappers for backend capabilities (`*_enable`, `*_data_format_set`, `*_test_pattern_set`, `*_request_buffer`, etc.).
- Dependencies/configuration: depends on `linux/iio/backend.h`, core device links, firmware-node references (`io-backends`, `io-backend-names`), devm action cleanup, and optional `CONFIG_DEBUG_FS` for per-backend `backendN/` debugfs files.
- Integration role: providers register an `iio_backend_info` with ops/caps/name/private data; consumers resolve backends by firmware reference, gain a module ref plus device link, and then use this file’s exported helpers as a stable indirection layer rather than calling provider ops directly.
- Risks: `iio_backend_from_indio_dev_parent()` explicitly rejects ambiguous “one frontend, multiple backends” lookup for ext-info helpers unless the frontend provides a more explicit mapping; `iio_backend_extend_chan_spec()` forbids backends from replacing frontend ext-info handlers; several getters validate enum ranges after provider callbacks, so buggy providers surface as `-EINVAL`.
- Study notes: this file is mostly policy and lifetime management, not hardware logic. The core pattern is “validate generic arguments, call optional backend op, bind cleanup with devm”.

## `sources/bpf-next/drivers/iio/industrialio-buffer.c`
- Purpose: IIO buffer core for read/write/poll paths, scan-mask sysfs, buffer activation/reconfiguration, demuxing, and newer DMA-BUF based queueing.
- Important symbols: `iio_buffer_read()/write()/poll()`, `iio_update_buffers()`, `iio_enable_buffers()/iio_disable_buffers()`, scan-mask helpers, demux machinery (`struct iio_demux_table`, `iio_buffer_update_demux()`), sysfs alloc/free (`iio_buffers_alloc_sysfs_and_mask()`), and DMA-BUF helpers around `struct iio_dmabuf_priv` and `struct iio_dma_fence`.
- Dependencies/configuration: depends on buffer access vtable methods (`read`, `write`, `store_to`, `enable`, `request_update`, DMA-BUF hooks, etc.), `iio_dev_opaque` locks, trigger attach/detach helpers, sysfs attribute generation from channel scan metadata, and kernel DMA-BUF / fence / reservation APIs.
- Integration role: central coordinator between device/channel metadata from `industrialio-core.c`, concrete buffer implementations via `buffer->access`, and userspace interfaces through char-dev fds and sysfs `buffer*`/`scan_elements`.
- Risks: multi-long `available_scan_masks` are only partially supported and explicitly called out as hazardous; `iio_verify_update()` enforces only one hardware buffer at a time; failures during enable/disable cause aggressive teardown via `iio_buffer_deactivate_all()` rather than recovery; DMA-BUF flows rely on correct reservation/fence discipline from both sides.
- Study notes: the critical path is config validation -> optional per-buffer `request_update` -> disable current set -> activate/deactivate list membership -> recompute scan bytes/demux -> enable buffers/trigger. The DMA-BUF enqueue path adds fences before delegating to the buffer backend and signals completion asynchronously via `iio_buffer_signal_dmabuf_done()`.

## `sources/bpf-next/drivers/iio/industrialio-configfs.c`
- Purpose: creates the top-level IIO configfs subsystem rooted at `iio`.
- Important symbols: exported `iio_configfs_subsys`, trivial root `config_item_type`, `iio_configfs_init()` and `iio_configfs_exit()`.
- Dependencies/configuration: pure configfs/module plumbing; no device-specific logic.
- Integration role: shared root used by software-device and software-trigger modules to register default configfs groups under the IIO namespace.
- Risks: minimal; subsystem registration failure is returned directly, and there is no extra teardown complexity beyond unregistering the subsystem.
- Study notes: this is an anchor module. The exported subsystem object is the main API surface.

## `sources/bpf-next/drivers/iio/industrialio-core.c`
- Purpose: main IIO core for device allocation/registration, sysfs/debugfs exposure, clock/timestamp handling, channel attribute creation, char-device setup, and high-level unregister/cleanup ordering.
- Important symbols: `iio_bus_type`, `iio_device_alloc()/free()`, `__iio_device_register()`, `iio_device_unregister()`, `iio_device_register_sysfs_group()`, `iio_format_value()`, `iio_str_to_fixpoint()`, channel attribute builders `__iio_add_chan_devattr()` / `iio_device_add_channel_sysfs()`, and clock helpers `iio_device_set_clock()` / `iio_get_time_ns()`.
- Dependencies/configuration: builds on `iio_dev_opaque`, buffer/event/trigger submodules, `CONFIG_DEBUG_FS`, character-device allocation via `alloc_chrdev_region`, firmware-node label lookup, and device-provided callbacks in `indio_dev->info`.
- Integration role: orchestrator that ties together per-channel metadata, sysfs groups, debugfs, event sets, attached buffers, trigger-consumer support, and the final device node/cdev lifecycle.
- Risks: registration assumes driver metadata is coherent; explicit checks reject duplicate `scan_index` values and mixing `read_label` with per-channel `extend_name`; available scan masks with multi-long width are only “sanity warned”, not fully fixed; unregister sets `indio_dev->info = NULL` under lock so open file handles must tolerate teardown.
- Study notes: `__iio_device_register()` ordering matters: debugfs -> buffer sysfs/masks -> device sysfs -> eventset -> trigger consumer -> cdev setup. Attribute naming logic in `__iio_device_attr_init()` is central to the ABI shape of channel sysfs filenames.

## `sources/bpf-next/drivers/iio/industrialio-event.c`
- Purpose: event queueing, event char-fd handling, and dynamic sysfs generation for per-channel event configuration/value attributes.
- Important symbols: internal `struct iio_event_interface`, `iio_push_event()`, `iio_event_getfd()`, event sysfs handlers (`iio_ev_state_*`, `iio_ev_value_*`, `iio_ev_label_show()`), and registration helpers `iio_device_register_eventset()` / `iio_device_unregister_eventset()`.
- Dependencies/configuration: uses `kfifo` for fixed-size event buffering, waitqueues for blocking reads/poll, ioctl handler registration into the core device, and event callback methods from `indio_dev->info` (`read_event_config`, `write_event_value`, etc.).
- Integration role: supplies both userspace data plane for event records and control plane for event-related sysfs attributes; integrates with core device registration and teardown.
- Risks: `iio_push_event()` silently drops events if no event interface exists or if the FIFO is full; comment requires callers not to invoke it concurrently per device; only one userspace event fd is allowed at a time via the busy bit.
- Study notes: sysfs event attribute names are constructed from event type, direction, and info enums; ioctl `IIO_GET_EVENT_FD_IOCTL` is the bridge from the main device fd to the dedicated anon-inode event fd.

## `sources/bpf-next/drivers/iio/industrialio-gts-helper.c`
- Purpose: helper library for light-sensor style gain/time/scale conversions, plus generation of `read_avail` tables for scales and integration times.
- Important symbols: `struct iio_gts` workflows via `devm_iio_init_iio_gts()`, conversion/query helpers such as `iio_gts_total_gain_to_scale()`, `iio_gts_all_avail_scales()`, `iio_gts_avail_scales_for_time()`, `iio_gts_find_gain_time_sel_for_scale()`, and gain compensation helpers when integration time changes.
- Dependencies/configuration: relies on `iio_gain_sel_pair`, `iio_itime_sel_mul`, nano/micro fixed-point conventions, `sort()`, overflow helpers, and devm cleanup.
- Integration role: reusable math/lookup layer for drivers that expose scale and integration time in standard IIO format without duplicating table generation and selector mapping logic.
- Risks: strict sanity checks reject non-positive selectors/gains/multipliers and multiplication overflow; several helpers require exact divisibility of total gain fractions and return `-EINVAL` otherwise; “best possible” gain helpers may return non-exact fallback semantics that callers must interpret correctly.
- Study notes: the availability-table build has two products: per-time scale tables and one merged unique sorted scale table. Time-table preference order matters because some search helpers iterate `itime_table` in the provided order.

## `sources/bpf-next/drivers/iio/industrialio-sw-device.c`
- Purpose: configfs-backed registry and factory for software IIO device types and instances.
- Important symbols: global type list with `iio_register_sw_device_type()` / `iio_unregister_sw_device_type()`, instance constructors `iio_sw_device_create()` / `iio_sw_device_destroy()`, and configfs group ops `device_make_group()` / `device_drop_group()`.
- Dependencies/configuration: depends on the exported configfs subsystem from `industrialio-configfs.c`, module refcounting on device-type owners, and per-type probe/remove ops.
- Integration role: exposes `/config/iio/devices/<type>/<instance>` style creation flow where registering a type creates a default configfs subgroup and creating a configfs item probes a software device instance.
- Risks: duplicate type names are rejected; failed `configfs_register_default_group()` leaves the list entry intact here, unlike the trigger variant, so callers need to notice the returned error and clean up appropriately; object lifetime depends on both configfs reference counting and manual module refs.
- Study notes: the type name comes from the parent configfs group’s `ci_name`, so configfs hierarchy directly selects the software-device backend.

## `sources/bpf-next/drivers/iio/industrialio-sw-trigger.c`
- Purpose: software-trigger analogue of `industrialio-sw-device.c`, using configfs to register trigger types and instantiate software triggers.
- Important symbols: `iio_register_sw_trigger_type()` / `iio_unregister_sw_trigger_type()`, `iio_sw_trigger_create()` / `iio_sw_trigger_destroy()`, and configfs ops `trigger_make_group()` / `trigger_drop_group()`.
- Dependencies/configuration: same configfs root subsystem, module refcounting, and per-type trigger probe/remove ops.
- Integration role: creates `/config/iio/triggers/<type>/<instance>` backed software triggers usable by the wider trigger subsystem.
- Risks: better error rollback than the software-device version: if configfs default-group registration fails, this file removes the type from the global list before returning; only exact type-name matches are accepted.
- Study notes: structurally almost identical to the software-device module, so differences are mostly in object types and the explicit rollback path on registration failure.

## `sources/bpf-next/drivers/iio/industrialio-trigger.c`
- Purpose: trigger core for registration, trigger-to-consumer attachment, sub-IRQ fanout, trigger polling, trigger sysfs, and trigger object lifetime management.
- Important symbols: global trigger list and IDA, `iio_trigger_register()/unregister()`, `iio_trigger_poll()` / `_nested()`, `iio_trigger_attach_poll_func()` / `detach`, `iio_trigger_set_immutable()`, `current_trigger` sysfs handlers, trigger allocation APIs `__iio_trigger_alloc()` / `__devm_iio_trigger_alloc()`, and own-device validation helpers.
- Dependencies/configuration: uses IRQ descriptor allocation for `CONFIG_IIO_CONSUMERS_PER_TRIGGER` sub-IRQs, `iio_poll_func`, module refs on consuming drivers, and the core device sysfs-group registration path.
- Integration role: bridges concrete trigger producers with IIO devices that consume them, including both buffered data paths and triggered-event paths.
- Risks: duplicate trigger names are rejected only after `device_add()`, so registration has a two-step rollback path; `iio_trigger_poll()` assumes hardirq context and only runs when `use_count` is zero; attach/detach correctness depends on balanced module refs and IRQ allocation; one trigger can multiplex only up to `CONFIG_IIO_CONSUMERS_PER_TRIGGER`.
- Study notes: the sub-IRQ pool is the key implementation detail: one hardware/software trigger fans out to multiple consumer pollfunc IRQs. `current_trigger_store()` validates both device-side and trigger-side constraints before swapping refs.

## `sources/bpf-next/drivers/iio/industrialio-triggered-event.c`
- Purpose: tiny helper for drivers that want triggered events, bundling pollfunc allocation and mode-bit management.
- Important symbols: `iio_triggered_event_setup()` and `iio_triggered_event_cleanup()`.
- Dependencies/configuration: depends on `iio_alloc_pollfunc()`, `iio_dealloc_pollfunc()`, `iio_device_id()`, and trigger-consumer infrastructure.
- Integration role: driver convenience wrapper used before device registration to allocate `pollfunc_event` and mark `INDIO_EVENT_TRIGGERED`; cleanup reverses only those local effects.
- Risks: setup only allocates/configures the pollfunc and mode bit; it does not attach the trigger itself, so callers still depend on the wider registration/trigger core flow.
- Study notes: this file is intentionally narrow. It is best read as a thin adapter over the general trigger machinery rather than an independent subsystem.
