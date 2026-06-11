## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_context.c`
- Purpose: owns VMCI context lifetime and per-context state: global CID registry, datagram queues, doorbell registration/pending state, notifier subscriptions, checkpoint import/export, and privilege/ownership queries.
- Important symbols: `ctx_list` is the global RCU-protected context list guarded by `ctx_list.lock`; `vmci_ctx_create/get/put/destroy` implement kref-based lifetime; `vmci_ctx_enqueue_datagram` and `vmci_ctx_dequeue_datagram` manage per-context datagram queues and notify/waitqueue wakeups; `vmci_ctx_notify_dbell` bridges doorbell signaling into guest/host delivery paths.
- Dependencies: relies on `vmci_handle_arr_*` for queue-pair/doorbell handle sets, `vmci_datagram_dispatch` for event delivery, `vmci_dbell_*` for doorbell privilege checks and host callbacks, `vmci_qp_broker_*` for queue-pair cleanup, and Linux RCU/kref/waitqueue primitives.
- Integration role: central authority for whether a VM/host context exists and what resources are attached to it; used by routing, datagram delivery, doorbell notification, host ioctl handling, and queue-pair broker cleanup.
- Risks: mixed locking domains are subtle (`ctx_list.lock`, per-context `lock`, RCU, kref); some helpers allocate with `GFP_ATOMIC` under locks; `vmci_ctx_rcv_notifications_get` currently hands back only doorbells (`qp_handle_array` forced `NULL`); `event_hnd` parameter is unused here, suggesting ABI compatibility baggage rather than active behavior.
- Study notes: follow teardown carefully in `ctx_free_ctx` because it is the convergence point for notifier events, queue-pair detach, datagram freeing, notify-page unmapping, and cred release.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_context.h`
- Purpose: public internal header for VMCI context state, checkpoint/notification ioctl payloads, and context APIs shared across host/guest/datagram/queue-pair code.
- Important symbols: `struct vmci_ctx` aggregates CID, refcount, datagram queue counters, queue-pair/doorbell handle arrays, notifier list, host waitqueue, privilege flags, cred, and notify-page mapping state; checkpoint type enum defines the supported serialized state classes.
- Dependencies: includes `vmci_handle_array.h` and `vmci_datagram.h`; exposes `vmci_deny_interaction()` as the privilege gate reused by datagram, doorbell, and notification code.
- Integration role: this is the shared contract that lets host ioctl code, routing, queue-pair broker, and doorbell/datagram subsystems all talk about a “context” consistently.
- Risks: comments document that `queue_pair_array` is not protected by `context->lock` in all paths, so readers need to respect the queue-pair subsystem’s locking model; several structs are ABI-facing ioctl payloads, so field layout changes are compatibility-sensitive.
- Study notes: the notify mechanism is explicitly host-specific and page-backed; checkpoint enums show which context state the driver considers migratable from this layer.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_datagram.c`
- Purpose: implements host/guest VMCI datagram endpoint registration and message dispatch, including privilege enforcement, routing to host callbacks vs guest context queues, and delayed callback execution.
- Important symbols: `struct datagram_entry` is a host-side datagram endpoint resource; `vmci_datagram_dispatch()` is the main router; `dg_dispatch_as_host()` handles host-local and host-to-guest delivery; `vmci_datagram_invoke_guest_handler()` runs guest-received handlers; `vmci_datagram_create_handle{,_priv}` and `vmci_datagram_destroy_handle` manage endpoint resources.
- Dependencies: uses `vmci_resource_*` for handle lookup/lifetime, `vmci_route()` for route choice, `vmci_ctx_enqueue_datagram()` for guest delivery, `vmci_event_dispatch()` for hypervisor event datagrams, and `vmci_send_datagram()` for guest-to-hypervisor sends.
- Integration role: this is the message plane tying together host kernel clients, guest contexts, and hypervisor transport semantics.
- Risks: delayed host callbacks consume a bounded global queue (`VMCI_MAX_DELAYED_DG_HOST_QUEUE_SIZE`); privilege is attached to the full host handle but to context IDs for guest endpoints; synchronous host callbacks may run under calling context unless `run_delayed` or host-to-host special case applies.
- Study notes: the routing split is strict: hypervisor destinations only go through guest transport, and VM-to-VM traffic is blocked in host dispatch even if route selection reaches the host path.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_datagram.h`
- Purpose: small header for internal datagram queue entries, send/receive ioctl struct, and non-public dispatch APIs.
- Important symbols: `struct vmci_datagram_queue_entry` shadows `dg_size` outside pageable payload memory so queue operations under spinlock can use the size safely; `VMCI_MAX_DELAYED_DG_HOST_QUEUE_SIZE` limits deferred host callback pressure.
- Dependencies: includes `vmci_context.h`, so datagram internals are tightly coupled to context management.
- Integration role: shared by context queuing code and datagram dispatch code; not a full public API header.
- Risks: queue entry size shadowing must stay consistent with `VMCI_DG_SIZE(dg)`; this header reflects internal assumptions about lock-safe queue metadata.
- Study notes: the internal queue entry is the key abstraction for guest-context inbound datagram queues.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_doorbell.c`
- Purpose: manages doorbell resources, notify-index allocation, hypervisor link/unlink messages, and callback dispatch for host-side doorbells plus notification bitmap scanning for guest personality.
- Important symbols: `struct dbell_entry` combines resource identity, hashed notify index, callback/work item, privilege flags, and `active` state; `dbell_index_table_add/remove/find` maintain the notify-index hash; `vmci_doorbell_create/destroy` manage resource lifetime; `vmci_dbell_host_context_notify` dispatches host notifications; `vmci_dbell_scan_notification_entries` processes guest bitmap bits.
- Dependencies: uses `vmci_resource_*`, `vmci_send_datagram()` to link/unlink/register bitmap with hypervisor, and `vmci_context_get_priv_flags()` for guest doorbell privilege derivation.
- Integration role: doorbells are the lightweight notification plane alongside datagrams; guest interrupt handling feeds bitmap bits here, and host ioctl/context code uses doorbell registration/notify helpers.
- Risks: index allocation tries to reuse scarce page-sized bitmap slots with a mix of recycling and round-robin, so correctness depends on the table lock; delayed callbacks require careful refcount handling; destroy tolerates hypervisor unlink mismatch after guest state loss.
- Study notes: this code distinguishes “registered doorbell resource” from “linked notify bitmap entry”; both must exist for guest-side notifications to work end-to-end.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_doorbell.h`
- Purpose: exposes doorbell ioctl payload shape, checkpoint layout for doorbell mappings, and core host/guest doorbell helpers.
- Important symbols: `struct vmci_dbell_notify_resource_info` is host ioctl ABI for create/destroy/notify; `struct dbell_cpt_state` is explicitly checkpointed “as is”, making its binary layout compatibility-sensitive.
- Dependencies: includes `vmci_driver.h` for broader driver integration.
- Integration role: small ABI/contract surface between host ioctl layer, context checkpoint code, and doorbell engine.
- Risks: comments explicitly warn that changing `struct dbell_cpt_state` breaks checkpoint compatibility.
- Study notes: only doorbell checkpoint state is represented here; queue-pair notification receive uses different structures elsewhere.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_driver.c`
- Purpose: module-level orchestration for VMCI host/guest personalities and vsock transport callback registration.
- Important symbols: module params `disable_host` and `disable_guest`; `vmci_get_context_id()` chooses host vs guest context identity; `vmci_register_vsock_callback()` and `vmci_call_vsock_callback()` manage one registered callback with host-side one-shot semantics; `vmci_drv_init/exit` initialize event core then guest/host personalities.
- Dependencies: calls into `vmci_event_*`, `vmci_guest_*`, and `vmci_host_*`.
- Integration role: top-level glue that decides which personalities are live and exposes shared context ID semantics to the rest of the driver family.
- Risks: effective context identity depends on personality activation order/state; the vsock callback path has special host deduplication state (`vmci_vsock_cb_host_called`) that matters during dynamic activation.
- Study notes: module init only fails if both personalities are unavailable; event core is initialized before either personality.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_driver.h`
- Purpose: shared declarations for module-wide services and personality entry points.
- Important symbols: `struct vmci_obj` tags file-private pointers by kind; exported prototypes define the seam between common code and guest/host backends (`vmci_send_datagram`, `vmci_get_context_id`, personality init/exit/activity queries, `vmci_use_ppn64`).
- Dependencies: includes queue-pair and context headers, showing that many subsystems depend on these top-level declarations.
- Integration role: umbrella internal header for cross-file linkage.
- Risks: `vmci_pdev` is global shared device state; many subsystems assume it is valid when guest personality is active.
- Study notes: this header reveals the driver’s split-brain design: common code delegates transport/device specifics to guest/host personality implementations.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_event.c`
- Purpose: implements in-kernel VMCI event subscription, dispatch, and module-lifetime cleanup.
- Important symbols: `struct vmci_subscription`; `subscriber_array[VMCI_EVENT_MAX]` indexed by event; `vmci_event_subscribe/unsubscribe`; `vmci_event_dispatch()` validates payload size/event number then fan-outs through `event_deliver()`.
- Dependencies: uses RCU lists for callback traversal and mutex-protected subscription mutation; relies on VMCI event message types from API headers.
- Integration role: shared event bus for context-removal, context-ID-update, queue-pair peer attach/detach, and any hypervisor-to-host/guest VMCI events surfaced as event datagrams.
- Risks: callbacks run under `rcu_read_lock()` and must not sleep; subscription IDs come from a static incrementing allocator with bounded retry count; `vmci_event_exit()` expects subscribers to be gone already and warns otherwise.
- Study notes: `array_index_nospec()` is used before indexing the subscriber array, so there is explicit speculation-hardening around externally provided event IDs.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_event.h`
- Purpose: minimal header exposing event subsystem init/exit and datagram-dispatch entry point.
- Important symbols: just `vmci_event_init`, `vmci_event_exit`, `vmci_event_dispatch`.
- Dependencies: includes `linux/vmw_vmci_api.h`, where event payload types live.
- Integration role: intentionally narrow surface so event consumers do not depend on subscription internals defined in `vmci_event.c`.
- Risks: none beyond ABI expectations from API structs.
- Study notes: the actual subscribe/unsubscribe prototypes are likely from the public VMCI API header rather than this local header.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_guest.c`
- Purpose: guest personality PCI driver: probes VMware VMCI device, sets up MMIO/PIO transport, DMA buffers and notification bitmap, interrupt handling, hypervisor capability probing, guest context ID maintenance, and inbound/outbound datagram transport.
- Important symbols: `struct vmci_guest_device` holds mapped registers, DMA buffers, notification bitmap, and waitqueue; `vmci_send_datagram()` is the guest transport primitive guarded by `vmci_dev_spinlock`; `vmci_dispatch_dgs()` parses batches of inbound datagrams; interrupt handlers split datagram, notification bitmap, and DMA completion paths.
- Dependencies: uses `vmci_datagram_invoke_guest_handler`, `vmci_event_dispatch`, `vmci_dbell_scan_notification_entries`, `vmci_qp_guest_endpoints_exit`, PCI/DMA APIs, and module params for MSI/MSI-X control.
- Integration role: this file is the hardware-facing guest backend that makes datagrams, notifications, queue pairs, and context ID discovery work against the VMware virtual device.
- Risks: transport paths differ materially between MMIO/DMA and legacy I/O-port modes; inbound datagram parsing is buffer-boundary sensitive; global singleton state (`vmci_dev_g`, `vmci_pdev`, `vm_context_id`) means only one active guest device is assumed.
- Study notes: `vmci_get_vm_context_id()` lazily issues a hypercall-like datagram and caches the result; `vmci_guest_cid_update()` updates that cache on subscribed context-ID update events.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_handle_array.c`
- Purpose: tiny dynamic array utility for `struct vmci_handle`, used by contexts for queue-pair and doorbell tracking.
- Important symbols: `vmci_handle_arr_create`, `vmci_handle_arr_append_entry` with doubling-style growth capped by `max_capacity`, removal by swap-with-tail, and linear membership lookup.
- Dependencies: only depends on slab helpers and VMCI handle definitions.
- Integration role: lightweight building block used throughout context state and notification handoff.
- Risks: `append` may `krealloc` and update the caller’s pointer, so callers must always pass the address of the array pointer when growth is possible; operations are unsynchronized and rely on external locking.
- Study notes: the API is optimized for small unordered sets, not stable ordering.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_handle_array.h`
- Purpose: declares the flexible-array handle container and helper API.
- Important symbols: `struct vmci_handle_arr` stores `capacity`, `max_capacity`, `size`, and `entries[] __counted_by(capacity)`; `VMCI_HANDLE_ARRAY_DEFAULT_CAPACITY` is chosen to keep the default allocation small.
- Dependencies: none beyond VMCI handle definitions and standard kernel types.
- Integration role: shared utility header used by context, host notification copyout, and doorbell checkpoint export code.
- Risks: callers must respect `size` rather than `capacity`; changing the struct layout affects all array allocation logic.
- Study notes: the inline `vmci_handle_arr_get_size()` is heavily used in fast-path checks.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_host.c`
- Purpose: host personality character device (`/dev/vmci`) implementing userspace-facing ioctls for context management, datagrams, queue pairs, notifications, checkpoint state, and notify-flag mapping.
- Important symbols: `struct vmci_host_dev` is per-open file state; `vmci_host_open/close/poll/unlocked_ioctl` form the miscdevice interface; each ioctl is split into a focused helper like `vmci_host_do_init_context`, `vmci_host_do_send_datagram`, `vmci_host_do_recv_notifications`; `vmci_host_setup_notify` pins and maps a userspace notify byte.
- Dependencies: deeply integrated with `vmci_ctx_*`, `vmci_datagram_dispatch`, `vmci_qp_broker_*`, doorbell helpers, `vmci_call_vsock_callback`, and Linux usercopy/GUP/miscdevice APIs.
- Integration role: primary host-side control plane for VMX/userspace components to create VMCI contexts and interact with datagram/queue-pair/doorbell services.
- Risks: many ABI structs are copied to/from userspace and partially version-gated by `user_version`; notify setup pins a userspace page and stores a raw mapped byte pointer; context lifetime is tied to file lifetime, so cleanup paths must always release queue pairs and context refs.
- Study notes: `vmci_host_code_active()` is intentionally narrower than “host personality initialized” because it depends on active guest state and active users; host open alone does not create a context.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_queue_pair.c`
- Purpose: implements VMCI queue-pair allocation/attach/detach, host broker state machine, guest endpoint backing memory, queue buffer accessors, and quiesce/remap behavior.
- Important symbols: `struct vmci_qp` is the client-facing queue-pair object; `struct qp_broker_entry` tracks host-side broker state and guest memory mapping lifecycle; `enum qp_broker_state` encodes create/attach/shutdown x memory/no-memory; `vmci_qp_broker_alloc/set_page_store/detach/map/unmap` are the host broker core; `vmci_qpair_alloc/detach/enquev/dequev/peekv` are exported client APIs.
- Dependencies: uses contexts for ownership and cleanup, resources for handle allocation, routing for choosing host vs guest endpoint creation, guest transport for hypercalls, event subsystem for peer attach/detach notifications, and queue-header helpers from external VMCI definitions.
- Integration role: largest shared subsystem after contexts; it bridges guest memory-backed ring buffers, host broker bookkeeping, VMX compatibility modes, and local queue-pair cases.
- Risks: state machine complexity is high, especially around old/new VMX behavior, local queue pairs, host-created vs guest-created orientation swapping, and quiesce/unquiesce transitions; host access may fall back to saved headers when guest memory is unavailable; memory pinning/vmap/unmap paths must stay balanced.
- Study notes: there are effectively three layers here: guest endpoint allocation/hypercalls, host broker state, and generic queue read/write operations. Understanding attach orientation swap and `_MEM` vs `_NO_MEM` transitions is essential.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_queue_pair.h`
- Purpose: declarations and ABI structs for queue-pair allocation, attach metadata, page-store compatibility, and exported broker/client APIs.
- Important symbols: `struct vmci_qp_alloc_info`, `vmci_qp_set_va_info`, `vmci_qp_page_file_info`, and `vmci_qp_dtch_info` are ioctl-facing layouts; `struct vmci_qp_page_store` abstracts guest backing memory reference; `VMCI_QP_PAGESTORE_IS_WELLFORMED` is a minimal validity check.
- Dependencies: includes `vmci_context.h` because broker APIs are context-aware.
- Integration role: contract surface between host ioctl layer, guest/backend code, and clients using exported queue-pair APIs.
- Risks: compatibility comments around `vmci_qp_page_file_info.version` are important; field layout changes affect VMX interoperability.
- Study notes: the header documents the older page-file-based VMX flow vs newer UVA-backed flow, which explains the branching in the `.c` implementation.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_resource.c`
- Purpose: generic handle-to-resource registry with RCU lookup and kref/completion-based teardown, shared by datagrams, doorbells, and queue pairs.
- Important symbols: `vmci_resource_add/remove/by_handle/get/put`; `vmci_resource_find_id()` allocates non-reserved resource IDs; `vmci_resource_lookup()` matches by resource ID and permits wildcard context matching via `VMCI_INVALID_ID`.
- Dependencies: uses a global hashed table, RCU, spinlock, kref, and completion primitives.
- Integration role: common identity/lifetime substrate for multiple VMCI object classes so handles can be looked up uniformly from fast paths.
- Risks: lookup matches can succeed when either stored context or requested context is `VMCI_INVALID_ID`, which is intentional but broadens equality semantics; `vmci_resource_remove()` waits for outstanding references to drain before container destruction.
- Study notes: this file is the pattern for safe shared-resource lookup in the rest of the driver: RCU for readers, explicit unlink plus completion for teardown.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_resource.h`
- Purpose: declares resource types, the embedded `struct vmci_resource`, and the registry API.
- Important symbols: `enum vmci_resource_type` separates datagram, doorbell, guest queue-pair, and host queue-pair namespaces; `struct vmci_resource` embeds handle, type, hash node, kref, and completion.
- Dependencies: includes `vmci_context.h`, though the resource layer itself is generic.
- Integration role: shared base struct embedded in subsystem-specific entries.
- Risks: the resource object is not standalone-allocated here; container code must honor the remove/put lifecycle before freeing its enclosing object.
- Study notes: seeing `struct vmci_resource` embedded in datagram/doorbell/queue-pair entries makes ownership flow easier to follow.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_route.c`
- Purpose: centralized route decision engine for datagrams based on source/destination handles, whether a send came from VMX/guest, and which personalities are active.
- Important symbols: `vmci_route()` returns `VMCI_ROUTE_AS_HOST`, `VMCI_ROUTE_AS_GUEST`, or error after considering destination context (hypervisor, host, guest), source validity, and active host/guest devices.
- Dependencies: uses `vmci_host_code_active`, `vmci_guest_code_active`, `vmci_get_context_id`, and `vmci_ctx_exists`.
- Integration role: policy gate in front of datagram dispatch and queue-pair allocation route choice.
- Risks: host-context routing intentionally prefers guest transport in some mixed host+guest cases to remove ambiguity; VM-to-VM blocking is partly here and partly rechecked in dispatch.
- Study notes: source context may be rewritten from `VMCI_INVALID_ID` to the current context as part of routing, so callers must treat routing as mutating input.

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_route.h`
- Purpose: tiny header for route enum and route function prototype.
- Important symbols: `enum vmci_route { NONE, AS_HOST, AS_GUEST }`.
- Dependencies: only VMCI defs.
- Integration role: shared contract between routing logic and callers in datagram/queue-pair code.
- Risks: none in isolation; semantics live entirely in `vmci_route.c`.
- Study notes: despite its size, this header marks an important architectural seam: policy selection is isolated from transport execution.
