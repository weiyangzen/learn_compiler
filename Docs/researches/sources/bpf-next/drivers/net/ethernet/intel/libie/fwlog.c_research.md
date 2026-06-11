# Research: sources/bpf-next/drivers/net/ethernet/intel/libie/fwlog.c

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/libie/fwlog.c`
Purpose: shared firmware logging support using Intel admin queue commands plus a debugfs control/data interface and an in-memory ring of fixed-size log buffers.

Important symbols/configuration: ring helpers (`libie_fwlog_alloc_ring_buffs`, `libie_fwlog_realloc_rings`, `libie_fwlog_ring_full/empty`), AQ commands (`libie_aq_fwlog_set/get/register`), lifecycle (`libie_fwlog_init/deinit`, `libie_fwlog_reregister`), data ingestion (`libie_get_fwlog_data`), and multiple debugfs file ops for module levels, enable, log size, data, and message count.

Dependencies: debugfs, seq_file, vmalloc, PCI/device logging, `linux/net/intel/libie/fwlog.h`, external `send_cmd` callback through `fwlog->api`.

Integration role: reusable library for Intel drivers that support FW log AQ commands. It caches firmware support, mirrors current FW config locally, exposes user controls via debugfs, and buffers async log payloads from ARQ events.

Risks: lots of user-input parsing and debugfs mutable state; ring management intentionally overwrites oldest data when full; registration and configuration ordering matters; some operations refuse changes while logging is active. Memory use can grow up to multi-megabyte log rings.

Study notes: follow three layers: AQ protocol wrappers, local ring-buffer storage, debugfs UI. The ring stores raw fixed-size blocks, not parsed log lines.
