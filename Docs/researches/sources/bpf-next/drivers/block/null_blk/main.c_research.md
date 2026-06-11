# Research: sources/bpf-next/drivers/block/null_blk/main.c

Source group: `group-001066-bb99fcfbb4a4`
Grouped report: `Docs/researches/groups/group-001066-bb99fcfbb4a4_research.md`

## `sources/bpf-next/drivers/block/null_blk/main.c`
- Purpose: main implementation of the null block test driver, including module parameters, configfs-managed device instances, blk-mq request handling, optional memory backing, cache emulation, throttling, badblocks, polling, timer/softirq completion modes, and optional zoned-device integration.
- Important symbols/configuration: global module params (`g_submit_queues`, `g_poll_queues`, `g_memory_backed`, `g_discard`, `g_cache_size`, `g_zoned`, `g_irqmode`, `g_shared_tags`, etc.) seed default device configs; `NULLB_DEVICE_ATTR(...)` generates configfs attributes; `null_add_dev()` materializes a configured device; `null_queue_rq()` is the blk-mq submit entry; `null_process_cmd()`/`null_handle_cmd()` implement request semantics; `null_handle_flush()`, `null_handle_discard()`, and memory-copy helpers implement the in-memory backend.
- Dependencies: configfs subsystem, blk-mq, hrtimers, radix trees, badblocks, optional fault injection, optional zoned helpers from `zoned.o`, and layouts from `null_blk.h`.
- Integration role: this file is both the control plane and the data plane. Configfs groups create `nullb_device` objects, `power` toggles call `null_add_dev()`/`null_del_dev()`, and runtime I/O is dispatched through blk-mq ops defined here.
- Behavior highlights: can run as pure synthetic completion, memory-backed RAM disk, cached write-back device, bandwidth-throttled device, badblocks-injecting device, or zoned test target; supports queue-count live updates through `blk_mq_update_nr_hw_queues()`.
- Risks: many behaviors change based on config combinations, and some are sanitized at runtime (`discard` disabled without memory backing, queue mode forced away from legacy modes, queue counts capped); memory-backed cache code mixes radix-tree mutation with lock dropping/reacquisition and page state bits (`LOCK`/`FREE`), so it is a likely hotspot when studying race behavior.
- Study notes: start with `null_validate_conf()` and `null_add_dev()` to see how a device is shaped, then `null_queue_rq()` and `null_handle_cmd()` for request flow, then the configfs `power` attribute and generated `NULLB_DEVICE_ATTR` handlers to understand runtime reconfiguration limits.
