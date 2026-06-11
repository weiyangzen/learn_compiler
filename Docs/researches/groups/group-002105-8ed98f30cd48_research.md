## `sources/bpf-next/drivers/media/dvb-core/dvb_ca_en50221.c`
Purpose: EN50221 Common Interface core for DVB Conditional Access modules. It manages CAM slot lifecycle, link-layer negotiation, packet I/O, a monitoring kthread, and the `/dev/dvb/.../ca*` user API.

Important symbols/configuration:
- `struct dvb_ca_slot`: per-slot state machine (`DVB_CA_SLOTSTATE_*`), negotiated `link_buf_size`, `rx_buffer`, config tuple results, and CAM-change counters.
- `struct dvb_ca_private`: shared device state, wait queue, kthread, open/disconnect flags, slot array, and refcount.
- Module param `cam_debug` gates `dprintk`.
- Key protocol constants: `CTRLIF_*`, `CMDREG_*`, `STATUSREG_*`, `HOST_LINK_BUF_SIZE`, `RX_BUFFER_SIZE`.
- Exported IRQ hooks: `dvb_ca_en50221_camchange_irq`, `dvb_ca_en50221_camready_irq`, `dvb_ca_en50221_frda_irq`.
- Public lifecycle: `dvb_ca_en50221_init()` / `dvb_ca_en50221_release()`.

Dependencies:
- Hardware-facing callbacks via `struct dvb_ca_en50221 *pub`: `read_cam_control`, `write_cam_control`, `read_attribute_mem`, `write_attribute_mem`, `poll_slot_status`, `slot_reset`, `slot_shutdown`, `slot_ts_enable`, optional `read_data`/`write_data`.
- Uses `dvb_ringbuffer` for reassembly/queueing, `dvbdev` for device registration/open/release, `kthread`, wait queues, atomics, mutexes.

Integration role:
- Bridges low-level CAM transport to userspace `read()/write()/ioctl()` on the CA device.
- The kthread runs slot state machines: detect insert/remove, parse PCMCIA tuples, set config option, reset interface, negotiate link buffer size, then shuttle fragments into `rx_buffer`.

Risks:
- State handling is concurrency-heavy: slot lock, ioctl mutex, remove mutex, wait queue, atomics, and kthread wakeups must stay coherent.
- `dvb_ca_en50221_io_read_condition()` scans reassembled fragments by connection ID; malformed or partial fragment streams can starve reads until a terminating fragment arrives.
- Link reset fallback on read/write protocol errors is deliberate but can cause repeated reinit loops with unstable CAMs.
- Several hardware callback return values are trusted loosely; bad drivers can break protocol sequencing.

Study notes:
- The core logic is the slot state machine in `dvb_ca_en50221_thread_state_machine()`.
- Attribute parsing is strict: expects standard tuples and `"DVB_CI_V1.00"`.
- `read_data()`/`write_data()` have two modes: direct driver bulk I/O hooks or register-by-register fallback.

## `sources/bpf-next/drivers/media/dvb-core/dvb_demux.c`
Purpose: software DVB demultiplexer core. It allocates feeds/filters, parses MPEG-TS packets and PSI/SI sections, dispatches payloads to callbacks, and exposes the `dmx_demux` kernel API.

Important symbols/configuration:
- Module params: `dvb_demux_tscheck`, `dvb_demux_speedcheck`, `dvb_demux_feed_err_pkts`.
- Feed/filter allocators: `dvb_dmx_filter_alloc()`, `dvb_dmx_feed_alloc()`.
- Packet/section pipeline: `dvb_dmx_swfilter_packet()`, `dvb_dmx_swfilter_payload()`, `dvb_dmx_swfilter_section_packet()`, `dvb_dmx_swfilter_section_copy_dump()`.
- Entry points: `dvb_dmx_swfilter_packets()`, `dvb_dmx_swfilter()`, `dvb_dmx_swfilter_204()`, `dvb_dmx_swfilter_raw()`.
- Feed APIs: TS (`dmx_ts_feed_*`) and section (`dmx_section_feed_*`).
- Init/release: `dvb_dmx_init()`, `dvb_dmx_release()`.

Dependencies:
- `struct dvb_demux`, `struct dvb_demux_feed`, `struct dvb_demux_filter`, `dmx_demux` ABI from `<media/dvb_demux.h>`.
- CRC via `crc32_be`; locking via demux `mutex` and `spinlock`.
- Optional hardware hooks in `struct dvb_demux`: `start_feed`, `stop_feed`, `write_to_decoder`, `check_crc32`, `memcopy`.

Integration role:
- Central packet fanout layer between transport stream input and per-PID consumers.
- Supports TS packet feeds, PSI/SI section feeds, DVR-style full packet taps (`pid == 0x2000`), and memory frontend writes.

Risks:
- Feed list operations are protected, but lifecycle depends on correct state transitions (`FREE`/`ALLOCATED`/`READY`/`GO`).
- Section reassembly intentionally drops suspicious data on discontinuity/PUSI issues; callers relying on lossless capture need to track `buffer_flags`.
- `dvb_dmx_swfilter_packet()` walks the feed list under spinlock and invokes callbacks; callback design must tolerate that context.
- TS continuity/TEI tracking is best-effort and module-param dependent.

Study notes:
- The section reassembly path is the most subtle part; `pusi_seen` suppresses garbage at startup/discontinuity.
- `prepare_secfilters()` precomputes mask/mode combinations to make per-section matching cheap.
- `_dvb_dmx_swfilter()` handles partial packet boundaries and 204-byte packets with sync byte translation.

## `sources/bpf-next/drivers/media/dvb-core/dvb_frontend.c`
Purpose: DVB frontend core for tuning, events, ioctl/property translation, compatibility between DVBv3 and DVBv5 APIs, and the frontend tuning thread.

Important symbols/configuration:
- Module params: `frontend_debug`, `dvb_shutdown_timeout`, `dvb_force_auto_inversion`, `dvb_override_tune_delay`, `dvb_powerdown_on_sleep`, `dvb_mfe_wait_time`.
- `struct dvb_frontend_private`: thread state, event queue, tune state, DISEqC/tone/voltage state, zigzag/autotune variables.
- Tune-state bits `FESTATE_*`; `FESTATE_WAITFORLOCK`, `FESTATE_SEARCHING_*`, `FESTATE_LOSTLOCK` are composites.
- Thread/lifecycle: `dvb_frontend_start()`, `dvb_frontend_thread()`, `dvb_frontend_stop()`, `dvb_frontend_suspend()`, `dvb_frontend_resume()`.
- Property translation: `dvbv3_type()`, `dtv_property_cache_sync()`, `dtv_property_legacy_params_sync()`, `dvbv5_set_delivery_system()`, `dvbv3_set_delivery_system()`.
- Registration: `dvb_register_frontend()`, `dvb_unregister_frontend()`, `dvb_frontend_detach()`.

Dependencies:
- Heavy dependence on frontend driver ops (`set_frontend`, `read_status`, `tune`, `search`, `get_frontend_algo`, `set_tone`, `set_voltage`, tuner ops, DISEqC ops, power-management ops).
- Device registration via `dvbdev`.
- Media controller integration under `CONFIG_MEDIA_CONTROLLER_DVB`.

Integration role:
- Sits between userspace frontend ioctls and hardware-specific frontend drivers.
- Maintains the canonical `dtv_property_cache`, converts old `FE_SET_FRONTEND`/`FE_GET_FRONTEND` API to/from DVBv5 properties, and emits event queue updates for tune/status changes.

Risks:
- Thread/semaphore/event interactions are intricate; correctness depends on `fepriv->sem`, `wait_queue`, `wakeup`, and `fe->exit` sequencing.
- DVBv3 emulation is intentionally heuristic for multi-standard devices; delivery-system fallback can surprise legacy userspace.
- `dvb_frontend_swzigzag()` mutates cached tuning parameters transiently during software search; drivers must preserve cache semantics.
- Open-path MFE sharing and TS bus control have hardware-specific timing/ownership edge cases.

Study notes:
- `dvb_frontend_handle_ioctl()` is the main control-plane switch.
- `dtv_set_frontend()` is the core “commit cached properties to tune thread” path.
- For tuning behavior, distinguish three algorithms: `DVBFE_ALGO_HW`, `DVBFE_ALGO_SW`, and `DVBFE_ALGO_CUSTOM`.

## `sources/bpf-next/drivers/media/dvb-core/dvb_net.c`
Purpose: DVB network interface layer. It exposes `/dev/dvb/.../net*` ioctls to create/remove pseudo-netdevices that decapsulate DVB MPE or ULE traffic into Ethernet frames.

Important symbols/configuration:
- `struct dvb_net_priv`: per-netdev feed/filter handles, multicast state, ULE decoder state, work items, mutex.
- Feed modes: `DVB_NET_FEEDTYPE_MPE` vs `DVB_NET_FEEDTYPE_ULE`.
- RX modes: `RX_MODE_UNI`, `RX_MODE_MULTI`, `RX_MODE_ALL_MULTI`, `RX_MODE_PROMISC`.
- ULE decoder helpers: `reset_ule()`, `handle_one_ule_extension()`, `handle_ule_extensions()`, `dvb_net_ule_*()` pipeline.
- Netdevice ops: open/stop, dummy transmit, multicast list updates, MAC changes.
- Device lifecycle: `dvb_net_init()`, `dvb_net_release()` plus ioctl-driven `NET_ADD_IF`, `NET_GET_IF`, `NET_REMOVE_IF`.

Dependencies:
- Demux feed/filter allocation through `struct dmx_demux`.
- Linux netdev core (`alloc_netdev`, `register_netdev`, `netif_rx`, `eth_header` helpers).
- CRC32 for ULE verification.
- `dvbdev` for userspace control node registration.

Integration role:
- Converts broadcast MPEG transport payloads into host-visible network interfaces, using section feeds for MPE and TS feeds for ULE.
- Reconfigures demux filters when multicast/promiscuous state changes via workqueue-based restart.

Risks:
- ULE decoder is stateful across TS cells; continuity/PUSI/pointer-field handling is complex and easy to desynchronize.
- Feed restarts race with netdev state changes, so workqueues and `priv->mutex` are essential.
- `dvb_net_remove_if()` refuses removal while interface is in use, but removal sequencing also depends on module refcounting in ioctl paths.
- MPE path assumes one complete section per callback, matching demux API behavior.

Study notes:
- The ULE path is the most complex part; start from `dvb_net_ts_callback()` into `dvb_net_ule()`.
- MPE filtering encodes MAC address bytes into section filter offsets, so multicast mode translates into extra section filters.
- TX is intentionally sink-only: packets are dropped immediately; this is a receive decapsulation interface.

## `sources/bpf-next/drivers/media/dvb-core/dvb_ringbuffer.c`
Purpose: generic DVB ring buffer utility with byte-stream and packetized access helpers, including user-copy variants and disposal-aware packet iteration.

Important symbols/configuration:
- Core fields expected in `struct dvb_ringbuffer`: `pread`, `pwrite`, `data`, `size`, `error`, wait queue, spinlock.
- Packet markers: `PKT_READY`, `PKT_DISPOSED`.
- APIs: `dvb_ringbuffer_init`, `empty`, `free`, `avail`, `flush`, `reset`, `read[_user]`, `write[_user]`, `pkt_write`, `pkt_read[_user]`, `pkt_dispose`, `pkt_next`.
- Packet header format is implicit: 2-byte length + 1-byte status (`DVB_RINGBUFFER_PKTHDRSIZE` from header).

Dependencies:
- Header macros from `<media/dvb_ringbuffer.h>` such as `DVB_RINGBUFFER_WRITE_BYTE`, `PEEK`, `SKIP`.
- Kernel memory barriers (`smp_load_acquire`, `smp_store_release`, `READ_ONCE`) for single-reader/single-writer style coordination.

Integration role:
- Used by higher DVB cores for buffering protocol fragments or packet queues; in this subset, `dvb_ca_en50221.c` uses packetized mode for CAM message reassembly.

Risks:
- Concurrency model is subtle: correctness relies on pointer update ordering, not full locking around all operations.
- `pkt_write()` rolls back only `pwrite` on failure after header emission attempt; callers should understand partial-write expectations.
- Packet iteration/disposal assumes well-formed headers already present in the ring.

Study notes:
- The comments explain the intended memory-ordering pairs; they are part of the implementation contract.
- `pkt_dispose()` only compacts disposed packets from the head, so out-of-order disposal leaves holes until earlier packets are disposed.

## `sources/bpf-next/drivers/media/dvb-core/dvb_vb2.c`
Purpose: thin videobuf2 adapter for DVB demux/DVR-style capture buffers using `vb2-vmalloc`.

Important symbols/configuration:
- `DVB_V2_MAX_SIZE` caps requested buffer size to `4096 * 188`.
- Module param `vb2_debug` controls logging.
- `struct dvb_vb2_ctx` is external but clearly expected to hold queue state, spinlock, pending buffer list, streaming flags, current in-progress buffer, counters, and per-buffer flags.
- VB2 ops: `_queue_setup`, `_buffer_prepare`, `_buffer_queue`, `_start_streaming`, `_stop_streaming`.
- Public helpers: `dvb_vb2_init/release`, `stream_on/off`, `fill_buffer`, `reqbufs`, `querybuf`, `expbuf`, `qbuf`, `dqbuf`, `mmap`, `poll`.

Dependencies:
- Videobuf2 core APIs and `vb2_vmalloc_memops`.
- Demux buffer ABI types from `<media/dvb_vb2.h>` / `<media/dvbdev.h>`.

Integration role:
- Gives DVB code a standard MMAP-based buffer queue for userspace capture consumers.
- `dvb_vb2_fill_buffer()` is the key producer-side API: it copies demuxed bytes into queued vb2 buffers and completes them when full or on flush.

Risks:
- `dvb_vb2_fill_buffer()` tracks partial writes in `ctx->buf`/`remain`/`offset`; producers must call it consistently and respect `flush`.
- On stream-off, queued buffers are completed with `VB2_BUF_STATE_ERROR`; userspace must handle abrupt teardown.
- Only `VB2_MMAP` is supported here.

Study notes:
- This file is an adapter layer, not a demux itself.
- `dqbuf` propagates aggregated `ctx->flags` into `dmx_buffer.flags`, then clears them, so buffer-level status is edge-triggered.

## `sources/bpf-next/drivers/media/dvb-core/dvbdev.c`
Purpose: DVB core device registry. It manages adapters, per-type DVB devices, char-device minors, common open/release helpers, usercopy ioctl marshaling, and optional media-controller graph nodes.

Important symbols/configuration:
- Global registries/locks: `dvb_adapter_list`, `dvb_minors[]`, `dvbdev_register_lock`, `minor_rwsem`, `dvbdev_mutex`.
- `dnames[]` maps `enum dvb_device_type` to user-visible node names.
- Dynamic vs static minor allocation depends on `CONFIG_DVB_DYNAMIC_MINORS`.
- Common entry points: `dvb_register_adapter`, `dvb_unregister_adapter`, `dvb_register_device`, `dvb_remove_device`, `dvb_unregister_device`, `dvb_device_get/put`, `dvb_generic_open/release/ioctl`, `dvb_usercopy`.
- Optional helpers: `dvb_module_probe/release` for I2C subdevices.
- Init/exit: `init_dvbdev()` / `exit_dvbdev()` create the `DVB_MAJOR` char range and `dvb` class.

Dependencies:
- Core kernel device model (`class_create`, `device_create`, `cdev_add`).
- Media controller integration under `CONFIG_MEDIA_CONTROLLER_DVB`.
- I2C subsystem under `CONFIG_I2C`.

Integration role:
- Every higher DVB subsystem in this subset registers its user-facing node through this file.
- `dvb_device_open()` swaps generic file ops to per-device ops and pins the `dvb_device` via kref.
- `dvb_usercopy()` centralizes ioctl argument copying for variable-sized command structs.

Risks:
- Minor/device registration rollback paths are long; media-entity creation and `device_create()` failures must remain in sync with kref/minor bookkeeping.
- `dvb_generic_open()` uses decrementing counters (`users`, `readers`, `writers`) as availability budgets; callers must pair with `dvb_generic_release()`.
- Media graph creation is optional and multi-entity linking has assumptions about entity counts and pad layout.

Study notes:
- For understanding the rest of DVB core, this is the registration backbone.
- `dvb_register_device()` also deduplicates copied `file_operations` per module/type/template to avoid leaks across repeated probe/remove cycles.
