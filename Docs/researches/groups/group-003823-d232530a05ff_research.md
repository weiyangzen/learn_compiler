## `sources/bpf-next/include/linux/virtio_vsock.h`
Defines the internal virtio-vsock transport contract above the UAPI header: SKB layout helpers, per-socket state (`struct virtio_vsock_sock`), packet metadata (`struct virtio_vsock_pkt_info`), and the transport vtable (`struct virtio_transport`). Key symbols are `VIRTIO_VSOCK_SKB_HEADROOM`, `virtio_vsock_hdr()`, the alloc/queue helpers, RX/TX virtqueue indices, and the large set of `virtio_transport_*` prototypes that higher layers call for stream/dgram/seqpacket operations and credit-based flow control. Depends on `socket.h`, `sock.h`, `af_vsock.h`, and `uapi/linux/virtio_vsock.h`; risks/study points are SKB head/data_len invariants, locking split between `tx_lock` and `rx_lock`, and the fact that `virtio_vsock_hdr()` assumes the header lives at `skb->head`.

## `sources/bpf-next/include/linux/vm_event_item.h`
Enumerates VM event counters consumed by vmstat and memory-management accounting, with conditional expansion across zones and kernel features. The important mechanism is the macro-generated `FOR_ALL_ZONES(xx)` plus many `#ifdef CONFIG_*` gated items, ending in `NR_VM_EVENT_ITEMS`; non-THP builds deliberately make some THP constants compile-time traps via `BUILD_BUG()`. Integration is with per-CPU/event accounting code, and the main risk is enum layout drift across configs, which means any code indexing or exporting these counters must match the exact build configuration.

## `sources/bpf-next/include/linux/vmalloc.h`
Public/internal vmalloc/vmap interface: flags for `vm_struct`, metadata structures (`vm_struct`, `vmap_area`), high-level allocators (`vmalloc`, `vzalloc`, `vmap`, `vunmap`), and low-level area management APIs. Notable details are the `*_noprof` functions wrapped by `alloc_hooks`, architecture override hooks for huge-vmap support, `get_vm_area_size()` subtracting the guard page unless `VM_NO_GUARD` is set, and MMU/SMP-dependent helpers such as `pcpu_get_vm_areas()`. Dependencies span page-table types, rbtrees, notifier hooks, and arch `asm/vmalloc.h`; study the flag semantics carefully because misusing `VM_NO_GUARD`, `VM_FLUSH_RESET_PERMS`, or huge-vmap assumptions can create subtle safety or teardown bugs.

## `sources/bpf-next/include/linux/vmcore_info.h`
Declares the crashdump/vmcore metadata interface used to publish build- and layout-sensitive facts to kdump consumers. Core symbols are the note sizing macros, `crash_notes`, `vmcoreinfo_append_str()`, and the `VMCOREINFO_*` formatting macros for symbols, sizes, offsets, config bits, and build ID. Integration is with ELF note generation and crash paths; the ABI sensitivity is high because offsets/sizes emitted here must match the running kernel image exactly.

## `sources/bpf-next/include/linux/vmpressure.h`
Provides the memcg-backed vmpressure API and the `struct vmpressure` state used to aggregate scanned/reclaimed ratios and eventfd listeners. Important fields are the scanned/reclaimed counters protected by `sr_lock`, the registered event list protected by `events_lock`, and the async `work_struct`; under `CONFIG_MEMCG` real APIs exist, otherwise calls compile to no-ops. Integration is with reclaim and cgroup memory pressure notifications; study the dual-lock design and config stubbing, since callers must tolerate the feature disappearing entirely in non-memcg builds.

## `sources/bpf-next/include/linux/vmstat.h`
Central memory-statistics API: per-CPU VM event counters, global/node/zone atomic stats, NUMA event helpers, and folio-aware wrappers. Important pieces are `struct vm_event_state`, the `count_vm_event*()` inlines gated by `CONFIG_VM_EVENT_COUNTERS`, SMP vs non-SMP implementations of page-state modification, and name lookup helpers indexing into `vmstat_text[]`. Dependencies include `mmzone.h`, `vm_event_item.h`, per-CPU primitives, and static keys; risks/study notes are racy-but-intentional counter semantics, byte-vs-page accounting for some node stats, and config-dependent behavior changes for NUMA, SMP, memcg, and debug features.

## `sources/bpf-next/include/linux/vmw_vmci_api.h`
Thin public kernel API for VMware VMCI services: datagrams, doorbells, event subscription, context queries, and queue-pair I/O. Most symbols are function prototypes layered on types from `vmw_vmci_defs.h`; `VMCI_KERNEL_API_VERSION` is currently pinned to v2, and `vmci_vsock_cb` exposes host/guest socket state changes. Integration is with the VMCI core driver and possibly vsock users; study error returns and lifetime/ownership rules because this header exposes handles but not implementations.

## `sources/bpf-next/include/linux/vmw_vmci_defs.h`
The main VMCI ABI/format definition header: MMIO register layout, capability/interrupt bits, resource IDs, error codes, protocol structs, queue-pair headers, datagram/event message formats, and queue-pointer helpers. Critical symbols include `struct vmci_handle`, `struct vmci_datagram`, `struct vmci_queue_header`, the IOCTL numbers, and inline helpers like `vmci_q_read_pointer()`, `vmci_qp_add_pointer()`, and `vmci_q_header_free_space()`. Integration spans hardware register programming, hypervisor messaging, user ABI, and queue synchronization; risks are explicit 32-bit/64-bit and endianness caveats (`vmci_q_set_pointer()` even notes big-endian issues), plus strong ABI coupling through packed/aligned message layouts.

## `sources/bpf-next/include/linux/vringh.h`
Host-side virtio ring helper API for accessing another party’s vring from kernel or userspace-backed memory. Key data types are `struct vringh`, `vringh_iov`, `vringh_kiov`, and the config ops; important helpers include init/getdesc/complete/need_notify variants for user, kernel, and optional IOTLB-backed paths, plus the endian conversion wrappers using `virtio_byteorder.h`. Integration is with vhost/virtio backends; study descriptor walking, notification suppression, IOTLB locking, and iov state-reset rules because mistakes here corrupt guest-visible ring state.

## `sources/bpf-next/include/linux/vt.h`
Small VT wrapper header around `uapi/linux/vt.h`, adding notifier event IDs and the `vt_kmsg_redirect()` API. The only config sensitivity is `CONFIG_VT_CONSOLE`, where the redirect helper is either real or a stub returning 0. Integration role is minimal but cross-subsystem: console/VT code can signal allocation, deallocation, write, update, and prewrite events.

## `sources/bpf-next/include/linux/vt_buffer.h`
Abstracts VT screen-buffer word access so console code can target RAM buffers or hardware text memory with shared helpers. Important symbols are `scr_writew`, `scr_readw`, `scr_memsetw`, `scr_memcpyw`, and `scr_memmovew`, each overridable by arch/platform-specific definitions such as VGA/MDA support. Study note: the helpers operate on 16-bit cell units but often take byte counts, so call sites must pass sizes consistently.

## `sources/bpf-next/include/linux/vt_kern.h`
Internal VT/console subsystem interface: console allocation/resizing, screen redraw and blanking, font/cmap/unimap operations, VT switching/events, keyboard ioctls, and notifier registration. Important integration points are `vc_allocate()`, `__vc_resize()`, `redraw_screen()`, `vt_event_post()`, `vt_waitactive()`, `register_vt_notifier()`, and the many `vt_do_*` keyboard helpers; `CONFIG_CONSOLE_TRANSLATIONS` heavily changes available functionality by replacing unimap/translation support with stubs. Risks/study notes are subsystem breadth and statefulness: many APIs mutate global console state (`fg_console`, `want_console`, `vt_spawn_con`) and some stubs return success while doing nothing, which matters for feature probing.

## `sources/bpf-next/include/linux/vtime.h`
Defines virtual CPU time-accounting entry points and wrappers across the native, generic, and disabled accounting configurations. Important symbols are the `vtime_user_*`, `vtime_guest_*`, `vtime_account_*` hooks, `vtime_task_switch()`, `vtime_account_guest_enter/exit()`, and the IRQ/softirq/hardirq accounting helpers that combine vtime and irqtime accounting. Integration is with scheduler/context-tracking paths; study config gating carefully because the same call sites degrade from full accounting to simple `PF_VCPU` flag twiddling when features are off.

## `sources/bpf-next/include/linux/w1.h`
Primary kernel header for the 1-Wire subsystem: ROM/register numbering, device/master/family objects, bus-master operation callbacks, family registration, and bus access primitives. Key structures are `w1_reg_num`, `w1_slave`, `w1_bus_master`, `w1_master`, and `w1_family`; the API exposes both core registration (`w1_add_master_device()`, `w1_register_family()`) and low-level wire operations (`w1_touch_bit()`, `w1_reset_bus()`, `w1_next_pullup()`). Dependencies include driver core, device model, OF matching, and atomic/list/mutex infrastructure; study locking/lifetime comments in `w1_master`, especially list vs bus mutex ordering and search/pullup behavior.

## `sources/bpf-next/include/linux/wait.h`
Core waitqueue implementation header: entry/head structures, add/remove/wake primitives, and the large family of `wait_event*` macros. Important symbols are `struct wait_queue_entry`, `struct wait_queue_head`, `default_wake_function`, `prepare_to_wait*()`, `finish_wait()`, and the `___wait_event()` macro pattern that underpins interruptible, killable, timeout, locked, and idle waits. This is widely integrated across the kernel; major study risks are memory-ordering requirements (`waitqueue_active()`/`wq_has_sleeper()` comments), exclusive waiter semantics, and macro control flow that can hide lock dropping and signal handling.

## `sources/bpf-next/include/linux/wait_api.h`
A compatibility shim that simply includes `linux/wait.h`. Its integration role is header-surface stabilization; there is no additional logic or ABI here.

## `sources/bpf-next/include/linux/wait_bit.h`
Builds hashed waitqueues on top of `wait.h` for waiting on individual bits or arbitrary variable addresses. Key types are `wait_bit_key` and `wait_bit_queue_entry`; important APIs/macros are `wait_on_bit*()`, `wait_var_event*()`, `wake_up_bit()`, `wake_up_var()`, `clear_and_wake_up_bit()`, and `store_release_wake_up()`, all with explicit acquire/release ordering commentary. Integration is with lock bits, page flags, and custom state variables; study the synchronization guarantees closely because correctness depends on paired wakeups and ordered loads/stores, not just sleeping behavior.

## `sources/bpf-next/include/linux/watch_queue.h`
Defines the watch_queue infrastructure for user-mappable notification delivery over pipes. Key structures are `watch_type_filter`, `watch_filter`, `watch_queue`, `watch`, and `watch_list`; important APIs include queue sizing/filtering, watch add/remove, queue init/clear, and `post_watch_notification()`, all behind `CONFIG_WATCH_QUEUE`. Dependencies include RCU, kref, pipe internals, and UAPI watch message formats; risks/study notes are lifetime complexity (`kfree_rcu`, dual object ownership) and filter-layout ABI because userspace consumes these records directly.

## `sources/bpf-next/include/linux/watchdog.h`
Generic watchdog subsystem contract for drivers and core code. The main abstractions are `struct watchdog_ops` and `struct watchdog_device`, with helpers for status bits (`WDOG_ACTIVE`, `WDOG_NO_WAY_OUT`, etc.), timeout validation, driver-data storage, pretimeout notification, registration, suspend/resume, and restart priority. Integration spans the device model, reboot/restart notifiers, and optional pretimeout governors; study notes are that `start` is mandatory while many ops are optional, and timeout validation mixes seconds with millisecond hardware limits, so unit handling matters.

## `sources/bpf-next/include/linux/win_minmax.h`
Declares a compact rolling min/max tracker used by networking and congestion-control style code. The state is just three `minmax_sample`s in `struct minmax`, with `minmax_get()` and `minmax_reset()` inline and the real rolling algorithms declared as `minmax_running_max()` / `minmax_running_min()`. Integration is simple and header-only except for the algorithm implementations; study note is that time/value are 32-bit, so wraparound behavior belongs to the out-of-line algorithm and must be understood there.

## `sources/bpf-next/include/linux/wireless.h`
Kernel-side wrapper over wireless extensions UAPI, only adding 32-bit compat event/point layouts under `CONFIG_COMPAT`. Important symbols are `compat_iw_point`, `__compat_iw_event`, and the various compat event-length macros used when marshaling ioctl/event data across compat syscalls. Integration is with legacy wireless-extensions handlers; the main ABI risk is structure sizing/alignment across native vs compat paths.

## `sources/bpf-next/include/linux/wkup_m3_ipc.h`
Header for TI AMx3 wakeup-M3 power-management IPC. It defines low-power state constants, `struct wkup_m3_ipc`, wake-source/scale-data structs, the operation table `wkup_m3_ipc_ops`, and the getter/setter entry points for the shared IPC object. Dependencies include remoteproc, mailbox, completions, debugfs, and MMIO; study notes are that the struct mixes transport state, PM policy, firmware naming, and SoC-specific knobs, so correctness depends on the implementation’s state machine rather than this header alone.

## `sources/bpf-next/include/linux/wm97xx.h`
Large private API and register-definition header for Wolfson WM97xx AC97 touchscreen/audio codecs. It contains variant IDs, register addresses/bitfields, polling/continuous-mode controls, GPIO enums, platform/machine ops, codec driver ops, the main `struct wm97xx`, and helper prototypes for register I/O, AUX ADC reads, GPIO control, suspend mode, and machine-op registration. Integration spans ALSA AC97, input, platform devices, and optional battery/touch subdevices; the main risks are heavy variant-specific bit semantics (`WM9705` vs `WM9712` vs `WM9713`) and mixed responsibilities inside `struct wm97xx`.

## `sources/bpf-next/include/linux/wmi.h`
ACPI WMI driver-core interface for enumerated WMI devices and drivers. Important pieces are `struct wmi_device`, `struct wmi_buffer`, packed UTF-16 `struct wmi_string`, `struct wmi_driver`, and the method/query/set/invoke helpers plus driver registration macros. Integration is with ACPI objects and the Linux driver model; study notes are the deprecated `notify` vs current `notify_new` split, `min_event_size` enforcement, and the fact that string conversion helpers operate on WMI’s UTF16-LE packed layout.

## `sources/bpf-next/include/linux/wordpart.h`
Tiny utility header for extracting upper/lower halves of integers and generating repeated-byte masks. Key macros are `upper_32_bits`, `lower_32_bits`, `upper_16_bits`, `lower_16_bits`, `REPEAT_BYTE`, `REPEAT_BYTE_U32`, and endianness-sensitive `aligned_byte_mask()`. Integration is broad but trivial; the only real caution called out here is that `REPEAT_BYTE(x)` is only sensible for byte-sized `x`.

## `sources/bpf-next/include/linux/workqueue.h`
Primary workqueue API and most of the inline/control-plane logic. It defines data-bit encoding for `work_struct`, delayed/RCU work wrappers, workqueue attributes and affinity scopes, static/stack initializers, queueing/cancel/flush helpers, system workqueue globals, workqueue flags, and allocation/registration APIs. Dependencies include timers, lockdep, cpumasks, RCU, and `workqueue_types.h`; major study areas are the packed `work->data` bit layout, per-cpu vs unbound semantics, memory-ordering guarantees documented on `queue_work()`, and the warning machinery discouraging flushing global system workqueues.

## `sources/bpf-next/include/linux/workqueue_api.h`
Another shim header, exposing the standard workqueue API by including `linux/workqueue.h`. No extra symbols or behavior are introduced.

## `sources/bpf-next/include/linux/workqueue_types.h`
Holds the minimal type definitions shared by workqueue consumers: forward declarations, `work_func_t`, `delayed_work_timer_fn()`, and `struct work_struct` itself. Integration role is to break include dependencies for code that only needs the type layout; the only config-sensitive field is the optional `lockdep_map`.

## `sources/bpf-next/include/linux/writeback.h`
Core writeback interface for filesystems, MM dirty throttling, and cgroup writeback. Important definitions are `enum writeback_sync_modes`, `struct writeback_control`, `struct wb_domain`, `struct dirty_throttle_control`, helpers like `wbc_to_write_flags()` / `wbc_to_tag()`, and the large set of inode/sb/writepages/dirty-throttling APIs. Dependencies span workqueues, FS, block layer, folios, backing-devs, flex proportions, and optional cgroup writeback; study risks are high because behavior changes materially with `CONFIG_CGROUP_WRITEBACK`, and several fields in `writeback_control` and `wb_domain` encode throttling policy rather than mere state.
