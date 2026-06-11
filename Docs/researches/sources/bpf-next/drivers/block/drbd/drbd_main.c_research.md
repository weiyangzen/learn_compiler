# Research: sources/bpf-next/drivers/block/drbd/drbd_main.c

Source group: `group-001061-7f251f86db20`
Grouped report: `Docs/researches/groups/group-001061-7f251f86db20_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_main.c`
Purpose: main DRBD core implementation for module init/exit, device/resource/connection lifecycle, thread startup/shutdown, socket/protocol framing, packet send paths, metadata read/write, bitmap transfer, transfer-log handling, and several utility control flows.

- Important areas and symbols:
  - Module/global setup:
    - Module params: `minor_count`, `usermode_helper`, `proc_details`, `allow_oos`, `disable_sendpage`, and optional fault injection knobs.
    - Globals exported in `drbd_int.h`: `drbd_devices`, `drbd_resources`, mempools, biosets, `drbd_ratelimit_state`.
  - Lifecycle:
    - `drbd_init()` / `drbd_cleanup()` register block major, netlink family, proc/debugfs, mempools, retry workqueue.
    - `drbd_create_resource()`, `conn_create()`, `drbd_create_device()`, `drbd_delete_device()`, `drbd_destroy_*()` manage the ownership graph with `kref`s and IDRs.
    - `drbd_init_set_defaults()` and `drbd_device_cleanup()` initialize/reset per-device runtime state.
  - Threads/work:
    - `drbd_thread_start()`, `_drbd_thread_stop()`, `drbd_thread_setup()` implement DRBD-managed kthreads with restart semantics.
    - `drbd_calc_cpu_mask()` / `drbd_thread_current_set_cpu()` distribute resource threads across CPUs.
    - `drbd_flush_workqueue()` injects a completion work item to drain sender work.
    - Retry path: global `retry` worker and `drbd_restart_request()` requeue postponed requests.
  - Transfer log and request coordination:
    - `tl_release()`, `_tl_restart()`, `tl_clear()`, `tl_abort_disk_io()` manipulate pending requests across disconnects and barrier ACKs.
  - Wire protocol send path:
    - `drbd_header_size()`, `prepare_header*()`, `__send_command()`, `conn_send_command()`, `drbd_send_command()` abstract protocol-version-dependent framing.
    - High-level senders include `drbd_send_protocol`, `drbd_send_sync_param`, `drbd_send_uuids`, `drbd_send_sizes`, `drbd_send_state*`, `drbd_send_ack*`, `drbd_send_dblock`, `drbd_send_block`, bitmap senders, ping senders.
    - Data path distinguishes copy send (`_drbd_send_bio`) from page-based send (`_drbd_send_zc_bio`, `_drbd_send_zc_ee`), gated by `disable_sendpage`, page safety, and protocol ack semantics.
  - Metadata:
    - `meta_data_on_disk` defines the 4 KiB superblock layout written/read on disk.
    - `drbd_md_write()`, `drbd_md_sync()`, `drbd_md_read()`, `drbd_md_mark_dirty()`, `drbd_uuid_*()` implement persistent metadata and UUID history handling.
    - `check_activity_log_stripe_size()` and `check_offsets_and_sizes()` validate on-disk layout invariants.
  - Bitmap:
    - `_drbd_send_bitmap()`, `fill_bitmap_rle_bits()`, `send_bitmap_rle_or_plain()`, `drbd_queue_bitmap_io()`, `drbd_bitmap_io()`, `w_bitmap_io()` cover transfer and serialized whole-bitmap operations.
- Dependencies:
  - Uses nearly all major kernel subsystems present in DRBD: block layer, sockets/TCP, crypto, workqueues, timers, kthreads, procfs, IDR, RCU, debugfs, generic netlink.
  - Strongly coupled with other DRBD translation units through helpers declared in `drbd_int.h`, especially request-state updates (`_req_mod`), bitmap functions, worker/receiver entry points, and debugfs/netlink helpers.
- Integration role:
  - This is the central implementation file connecting the block-device frontend to DRBD’s network replication backend and persistent metadata layer.
  - It also contains the protocol framing policy, so negotiated version/features affect nearly every packet emitted here.
- Risks:
  - Concurrency is dense: `req_lock`, socket mutexes, RCU reads, krefs, completion refs, and thread state transitions all interleave.
  - Many send paths return partial/transport errors that escalate to state machine transitions (`C_TIMEOUT`, `C_BROKEN_PIPE`, `C_PROTOCOL_ERROR`).
  - Metadata validation is strict and layout-sensitive; incorrect offsets, stripe params, or bitmap geometry can prevent attach or imply corruption.
  - Zero-copy/network send behavior depends on page provenance and ack protocol; getting this wrong can expose use-after-free or data-mutation-on-wire issues.
  - Cleanup code is multi-stage and reference-counted; device deletion depends on correct IDR removal order and RCU grace periods.
- Study notes:
  - Good reading order inside this file: lifecycle setup -> thread model -> send/protocol helpers -> metadata -> bitmap IO.
  - `drbd_send_dblock()` is the key write replication path; `drbd_md_read()/sync()` are the key persistence paths.
  - Watch version gates around protocol 95/100 and feature flags like `DRBD_FF_WSAME` and `DRBD_FF_WZEROES`; they materially change packet format and limits.
