## `sources/bpf-next/include/linux/skbuff.h`
- **Purpose:** Primary networking buffer definition header. It defines `struct sk_buff`, `struct skb_shared_info`, fragment representation, checksum/offload contracts, queue primitives, cloning/COW semantics, timestamp handling, metadata/extensions, and a large set of inline helpers used across the network stack and drivers.
- **Important symbols/configuration:** `CHECKSUM_*`, `SKB_*` sizing/alignment macros, `MAX_SKB_FRAGS`, `skb_frag_t`, `struct sk_buff_head`, `struct sk_buff`, `struct skb_shared_info`, `SKBTX_*`, `SKBFL_*`, `SKB_GSO_*`, `SKB_DST_NOREF`, `NET_IP_ALIGN`, `NET_SKB_PAD`. Many fields and helpers are config-gated: `CONFIG_NF_CONNTRACK`, `CONFIG_SKB_EXTENSIONS`, `CONFIG_PAGE_POOL`, `CONFIG_WIRELESS`, `CONFIG_IP_SCTP`, `CONFIG_NET_SOCK_MSG`, `CONFIG_NETWORK_PHY_TIMESTAMPING`, `CONFIG_XFRM`, `CONFIG_SKB_DECRYPTED`, and others.
- **Dependencies:** Pulls in core kernel types plus networking subsystems: checksum, flow dissector, netmem/page fragments, conntrack, DMA mapping, netdev features, BPF flow dissection, RCU, page pool, and optional skb extensions.
- **Integration role:** This is a layout-sensitive contract header for almost every packet path: protocol stacks, NIC drivers, GRO/GSO, netfilter, BPF, timestamping, zero-copy TX/RX, socket receive/send, and queue management. The comments explicitly warn that field ordering and bit positions are relied on by copy/clone fast paths and offset macros.
- **Risks:** High invariants density. Misusing `ip_summed`, `csum_start/csum_offset`, `dataref`, or header offsets can silently corrupt packets. Multiple helpers assume exact field placement (`CLONED_OFFSET`, `PKT_TYPE_OFFSET`, `SKB_BF_MONO_TC_OFFSET`). RCU rules apply to noref dsts. `skb_zcopy*()` and managed frag refs require careful lifetime handling. Many helpers change validity of timestamps/checksum state after `push`/`pull`/trim operations.
- **Study notes:** Track five themes: geometry (`head/data/tail/end`), sharing (`users`, `dataref`, headerless clones), non-linear storage (`frags`, `frag_list`, `netmem`), checksum state machine, and queue/list operations. The long top-of-file checksum documentation is operational, not decorative.

## `sources/bpf-next/include/linux/skbuff_ref.h`
- **Purpose:** Small helper layer for taking and releasing references on skb fragments.
- **Important symbols/configuration:** `__skb_frag_ref()`, `skb_frag_ref()`, `skb_page_unref()`, `__skb_frag_unref()`, `skb_frag_unref()`, and `napi_pp_put_page()`. `CONFIG_PAGE_POOL` changes unref behavior to recycle pages through page-pool when possible.
- **Dependencies:** Directly depends on `skbuff.h`, `netmem` reference helpers, and page-pool recycling.
- **Integration role:** Centralizes fragment refcounting so callers do not open-code `get_netmem()`/`put_netmem()` and page-pool recycling policy.
- **Risks:** `skb_frag_unref()` intentionally skips unref for `skb_zcopy_managed()` skbs, so callers must understand whether ubuf/managed-frag infrastructure owns page references. Incorrect recycle flag use can double-drop or leak.
- **Study notes:** This header is short but semantically important because skb fragment lifetime is now expressed in `netmem_ref`, not just `struct page *`.

## `sources/bpf-next/include/linux/skmsg.h`
- **Purpose:** BPF sockmap/sockhash message-path definitions for stream/message parsing, verdicting, redirection, and queued ingress message handling.
- **Important symbols/configuration:** `struct sk_msg_sg`, `struct sk_msg`, `struct sk_psock_progs`, `struct sk_psock`, `enum __sk_action`, `enum sk_psock_state_bits`, ring-iteration helpers (`sk_msg_iter_*`), queue helpers (`sk_psock_queue_msg()`, `sk_psock_dequeue_msg()`), refcount helpers (`sk_psock_get()/put()`), and redirection flags for `_sk_redir` under `CONFIG_NET_SOCK_MSG`. `CONFIG_BPF_STREAM_PARSER` gates `strparser` integration.
- **Dependencies:** BPF core (`struct bpf_prog`, `struct bpf_link`, `struct bpf_map`), `sk_buff`, scatterlists, TCP/socket internals, and `strparser`.
- **Integration role:** Provides the shared data model between BPF stream/message programs and socket transport code. `sk_psock` stores program attachments, callback overrides, ingress queues, corked messages, and work scheduling state.
- **Risks:** Several concurrency domains overlap: RCU user-data lookup (`sk_psock()`), `refcnt`, `ingress_lock`, callback lock, delayed work, and socket protocol replacement. The scatter-gather ring is wraparound-based (`start/curr/end`) and easy to misuse. UAPI compatibility note says `struct sk_msg_sg` must remain first in `struct sk_msg`.
- **Study notes:** Focus on how `sk_msg` models payload as SG segments plus copy bitmap, then how `sk_psock` queues/messages/verdicts interact with BPF hooks and redirected sockets.

## `sources/bpf-next/include/linux/slab.h`
- **Purpose:** Main slab/kmalloc allocator API header. It defines cache flags, cache creation interfaces, alignment rules, kmalloc bucket logic, and the allocation/free entry points used by the rest of the kernel.
- **Important symbols/configuration:** `_slab_flag_bits`, `SLAB_*` flags, `ZERO_SIZE_PTR`, `struct kmem_cache_args`, `kmem_cache_create()`, `KMEM_CACHE()`, `KMEM_CACHE_USERCOPY()`, `kmalloc_type()`, `kmalloc_index()`, `kmalloc()/kzalloc()/kcalloc()/krealloc()/kvmalloc()/kvcalloc()/kvfree()`, `KMALLOC_*` sizing constants, `kmalloc_caches`, `RANDOM_KMALLOC_CACHES_NR`, `CONFIG_MEMCG`, `CONFIG_ZONE_DMA`, `CONFIG_SLUB_TINY`, `CONFIG_RANDOM_KMALLOC_CACHES`, `CONFIG_SLAB_BUCKETS`.
- **Dependencies:** GFP/memory-allocation core, KASAN, memcg, RCU, workqueues, alloc tagging, list LRU, overflow helpers.
- **Integration role:** This is the generic allocator contract exposed to almost all kernel code. It also encodes allocator policy selection: slab cache vs large alloc, reclaimable vs DMA vs memcg buckets, alignment guarantees, usercopy whitelisting, and optional per-cache sheaves.
- **Risks:** A lot of behavior depends on config and compile-time constants. `kmalloc()` has compile-time fast paths that differ from dynamic-size paths. `SLAB_TYPESAFE_BY_RCU` comments describe subtle correctness requirements. `ZERO_SIZE_PTR` is intentionally non-NULL. Cache selection via `kmalloc_type()` is flag-sensitive and now includes randomized cache families.
- **Study notes:** The most useful reading path is: cache flags -> `kmem_cache_args` -> `kmem_cache_create()` generic dispatch -> kmalloc bucket sizing/type selection -> convenience allocators. The comments around `SLAB_TYPESAFE_BY_RCU` and `sheaf_capacity` are especially operational.

## `sources/bpf-next/include/linux/slimbus.h`
- **Purpose:** Public kernel interface for SLIMbus devices, drivers, value/information-element transfers, and audio stream setup.
- **Important symbols/configuration:** `struct slim_eaddr`, `enum slim_device_status`, `struct slim_device`, `struct slim_driver`, `struct slim_val_inf`, `struct slim_stream_config`, `slim_driver_register()`, `module_slim_driver()`, `slim_xfer_msg()`, `slim_read*()/write*()`, and stream lifecycle helpers (`slim_stream_allocate/prepare/enable/disable/unprepare/free`).
- **Dependencies:** Device model, module infrastructure, completions, OF/device tables, and audio-style stream semantics (`direction`, channel/port mapping).
- **Integration role:** Bridges generic driver-model registration with SLIMbus-specific addressing, logical-address acquisition, management messages, and stream runtime setup.
- **Risks:** `slim_val_inf.num_bytes` is constrained to fit SLIMbus slice size; callers need to respect that. Device availability and logical address validity are explicit state in `slim_device`. Stream configuration assumes 1:1 channel/port mapping and bounded channel/port counts.
- **Study notes:** The header is interface-only; the key mental model is that control-plane messaging (`slim_xfer_msg`) and data-plane stream setup (`slim_stream_*`) are separate.

## `sources/bpf-next/include/linux/sm501-regs.h`
- **Purpose:** Register and bitfield definitions for the Silicon Motion SM501 multifunction chip.
- **Important symbols/configuration:** Base offsets for system config, GPIO, I2C, SSP/UART/USB/DC/ZVPORT/AC97/uC/DMA/2D engine blocks; control bits like `SM501_SYSCTRL_*`, `SM501_MISC_*`, power gates/clocks, display controller registers, cursor regs, CRT/panel control bits, and 2D engine/CSC register offsets.
- **Dependencies:** None beyond the preprocessor; this is a pure register map.
- **Integration role:** Shared low-level hardware contract for drivers touching SM501 power, display, GPIO, I2C, USB, audio, DMA, or 2D engine functionality.
- **Risks:** This file is entirely offset/bitfield ABI. Any mistaken bit use writes hardware state. Several fields are masks with encoded values; mixing raw bit flags and encoded selectors would be easy. No typing or accessor helpers exist here.
- **Study notes:** Read it by subsystem block, not linearly: system/power, GPIO/I2C, display controller, then 2D/CSC. The display block has repeated panel/CRT patterns.

## `sources/bpf-next/include/linux/sm501.h`
- **Purpose:** Higher-level SM501 platform interface and board-data definitions on top of the raw register map.
- **Important symbols/configuration:** Control APIs `sm501_unit_power()`, `sm501_set_clock()`, `sm501_misc_control()`, `sm501_modify_reg()`. Platform-data structs: `sm501_platdata_fbsub`, `sm501_platdata_fb`, `sm501_platdata_gpio_i2c`, `sm501_reg_init`, `sm501_initdata`, `sm501_init_gpio`, `sm501_platdata`. Flags include `SM501FB_FLAG_*`, `SM501_USE_*`, `SM501_FLAG_SUSPEND_OFF`, and PPC-specific `smc501_readl()/smc501_writel()` endianness wrappers.
- **Dependencies:** Device model and framebuffer types (implied by `struct fb_videomode` usage), plus architecture-specific MMIO accessors.
- **Integration role:** Lets board/platform code describe which SM501 functions are enabled, how framebuffer outputs are routed, initial GPIO/register programming, optional GPIO-backed I2C buses, and power callbacks.
- **Risks:** This is legacy platform-data style configuration, so correctness depends on callers populating structs consistently. Endianness access changes on `CONFIG_PPC32`. `SM501_USE_ALL` is a broad hammer and may enable unsupported blocks if misused.
- **Study notes:** Pair this with `sm501-regs.h`: this file describes policy/configuration, while `sm501-regs.h` describes the actual hardware register surface.

## `sources/bpf-next/include/linux/smbdirect.h`
- **Purpose:** Kernel interface for SMB Direct (SMB over RDMA) sockets, negotiation parameters, send batching, RDMA send/recv, and MR registration.
- **Important symbols/configuration:** `struct smbdirect_buffer_descriptor_v1`, `struct smbdirect_socket_parameters`, flag bits `SMBDIRECT_FLAG_PORT_RANGE_ONLY_IB/IW`, logging classes (`SMBDIRECT_LOG_*`), creation/setup APIs (`smbdirect_socket_create_*`, `smbdirect_socket_set_initial_parameters()`, `smbdirect_socket_set_kernel_settings()`), connection lifecycle (`bind/listen/accept/connect/shutdown/release`), send batching (`smbdirect_send_batch_storage`, `smbdirect_init_send_batch_storage()`), data send/recv APIs, and MR registration helpers.
- **Dependencies:** RDMA core (`rdma_cm_id`, `ib_device_attr`, `ib_poll_context`, `rdma/rw.h`), networking (`struct net`, `struct net_device`), iterators, `seq_file`, and socket accept plumbing.
- **Integration role:** Exposes a transport-layer API for higher SMB code to negotiate RDMA parameters once, then use stable send/recv/RDMA-read-write operations and MR lifetime management.
- **Risks:** This is protocol- and transport-sensitive. Parameter fields are packed and negotiated constants; changing semantics breaks interoperability. There is an explicit temporary send-batch compatibility shim. MR invalidation and remote-key handling need careful coordination with callers.
- **Study notes:** Start with `smbdirect_socket_parameters`, then follow the lifecycle: create -> set parameters -> connect/listen -> send/recv -> RDMA MR registration -> teardown. The logging callback surface is useful for tracing transport behavior.

## `sources/bpf-next/include/linux/smc91x.h`
- **Purpose:** Platform configuration header for the SMC91x Ethernet driver family.
- **Important symbols/configuration:** Bus-access capability flags `SMC91X_USE_8BIT/16BIT/32BIT`, `SMC91X_NOWAIT`, `SMC91X_IO_SHIFT_*`, `SMC91X_USE_DMA`, LED mode constants `RPC_LED_*`, and `struct smc91x_platdata` with access flags, LED configuration, and `pxa_u16_align4` quirk.
- **Dependencies:** None beyond basic types.
- **Integration role:** Lets platform code describe how the NIC is wired and what access modes/quirks the driver must honor.
- **Risks:** The comment explicitly says `SMC91X_USE_32BIT` alone is invalid; driver requires 8-bit or 16-bit support. Wrong IO shift or bus-width flags would make MMIO/PIO access incorrect. `pxa_u16_align4` documents a platform-specific write bug workaround.
- **Study notes:** This is compact board-data surface area; the flags are the real content.

## `sources/bpf-next/include/linux/smp.h`
- **Purpose:** Generic SMP API header for cross-CPU calls, CPU bring-up/shutdown hooks, reschedule IPIs, and stable/unstable CPU ID accessors.
- **Important symbols/configuration:** `smp_call_func_t`, `smp_cond_func_t`, `struct __call_single_data`, `call_single_data_t`, `smp_call_function_single()`, `on_each_cpu*()` variants, `smp_send_reschedule()`, `smp_call_function*()` family, `smp_prepare_cpus()`, `__cpu_up()`, `smp_init()`, `raw_smp_processor_id()`, `smp_processor_id()`, `get_cpu()/put_cpu()`, and panic/crash stop hooks. The header has major `CONFIG_SMP` and `CONFIG_DEBUG_PREEMPT` split behavior.
- **Dependencies:** CPU masks, init, preemption/compiler/thread info, arch SMP hooks, and `smp_types.h`.
- **Integration role:** Defines the common interface that generic kernel code uses to invoke callbacks on remote CPUs or query the current CPU in a correctness-aware way.
- **Risks:** Many APIs require fast non-blocking callbacks and specific interrupt/preemption state. The `smp_processor_id()` rules are explicit; misuse is debug-checked under `CONFIG_DEBUG_PREEMPT`. UP fallbacks are stubs/macros, so code relying on real remote execution semantics must handle `!CONFIG_SMP`.
- **Study notes:** Separate three concepts: remote function calls, CPU hotplug/boot sequencing, and processor ID access rules. The `smp_send_reschedule()` macro also emits IPI trace metadata.

## `sources/bpf-next/include/linux/smp_types.h`
- **Purpose:** Defines the low-level queued node type shared by SMP call-single queues and irq_work-style infrastructure.
- **Important symbols/configuration:** Flag/type bits (`CSD_FLAG_LOCK`, `IRQ_WORK_*`, `CSD_TYPE_*`, `CSD_FLAG_TYPE_MASK`) and `struct __call_single_node` with `llist` node plus unioned flag storage and optional 64-bit `src/dst`.
- **Dependencies:** `llist.h` and `atomic_t`.
- **Integration role:** Provides the compact tagged node layout that higher-level SMP/irq-work code interprets differently depending on the encoded `CSD_TYPE_*`.
- **Risks:** The comment makes clear that queue flushing reads `u_flags` with regular loads and relies on this exact tagged layout. This is a shared-memory layout contract, not a generic container type.
- **Study notes:** Read this together with `smp.h`’s `__call_single_data`; `__call_single_node` is the minimal transport envelope, while `__call_single_data` adds callback payload.

## `sources/bpf-next/include/linux/smpboot.h`
- **Purpose:** Interface for registering per-CPU hotplug-managed kernel threads.
- **Important symbols/configuration:** `struct smp_hotplug_thread` and `smpboot_register_percpu_thread()/smpboot_unregister_percpu_thread()`. The descriptor includes lifecycle callbacks: `create`, `setup`, `cleanup`, `park`, `unpark`, `thread_should_run`, `thread_fn`, `selfparking`, and `thread_comm`.
- **Dependencies:** Basic kernel types plus `struct task_struct` and per-CPU task storage.
- **Integration role:** Standardizes how subsystems create one kernel thread per CPU that follows CPU online/offline transitions cleanly.
- **Risks:** Callbacks run in different contexts and phases; incorrect assumptions about locking, online state, or whether parking is handled internally (`selfparking`) can break hotplug behavior.
- **Study notes:** The struct comment is the core documentation here. The header is intentionally small because the policy is encoded in callback contracts rather than helper logic.
