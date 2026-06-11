# Research: sources/bpf-next/drivers/virtio/virtio_mem.c

Source group: `group-003509-8f1647ccdd94`
Grouped report: `Docs/researches/groups/group-003509-8f1647ccdd94_research.md`

## `sources/bpf-next/drivers/virtio/virtio_mem.c`
- Purpose: full `virtio-mem` guest driver for dynamic memory hotplug/unplug. It manages device-backed RAM as either Sub Block Mode (SBM) or Big Block Mode (BBM), translates device size requests into Linux memory add/remove/offline operations, and exposes a `virtio_driver`.
- Important symbols/config:
  - Module params: `unplug_online`, `force_bbm`, `bbm_block_size`.
  - Core state: `struct virtio_mem` with virtqueue request/response buffers, hotplug state, retry timer, notifier blocks, resource/memory-group metadata, and separate SBM/BBM tracking arrays.
  - State machines: `enum virtio_mem_sbm_mb_state` and `enum virtio_mem_bbm_bb_state`.
  - Retry/backpressure: `offline_threshold`, `offline_size`, `config_changed`, `wq_active`, `retry_timer_ms`.
- Dependencies: Linux memory hotplug APIs (`add_memory_driver_managed`, `remove_memory`, `offline_and_remove_memory`), page allocator/contig alloc, memory/PM notifier chains, `online_page` callback infrastructure, NUMA helpers, virtio request/response ABI from `linux/virtio_mem.h`.
- Integration role:
  - `virtio_mem_probe()` allocates driver state, initializes virtqueue/config, selects kdump vs hotplug mode, and queues initial work.
  - `virtio_mem_run_wq()` is the control loop: refresh config, clean leftovers, then plug or unplug toward `requested_size`.
  - SBM tracks per-memory-block plus per-subblock bitmaps; BBM tracks coarser per-big-block states.
  - Online/offline notifier callbacks keep internal state aligned with Linux MM and gate invalid onlining.
  - Fake-offline helpers let the driver reclaim online pages before unplugging while preserving MM invariants.
- Risks:
  - Locking is subtle: `hotplug_mutex`, notifier reentrancy, RCU device list, and temporary unlocks around MM calls. Many paths rely on exact ordering.
  - State counters are enforced with `BUG_ON`; any accounting bug is fatal.
  - Some failures are only partially recoverable (`add_memory()` cleanup note, unplug after partial progress, fake-offline rollback).
  - BBM/SBM mode choice and alignment can make parts of the device unusable.
- Study notes: read in this order: mode selection in `virtio_mem_init_hotplug()`, request transport (`virtio_mem_send_*`), SBM plug/unplug flow, BBM unplug flow, notifier callbacks, then kdump `/proc/vmcore` support.
