# Research: sources/bpf-next/drivers/acpi/apei/ghes.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/apei/ghes.c`
- Purpose: central GHES implementation for firmware-first hardware error handling across polled, IRQ, SCI/HED, SEA, NMI, and SDEI notification styles.
- Important symbols/configuration: global controls `ghes_disable`, `ghes_edac_force_enable`; pool/caching machinery `ghes_estatus_pool_init()`, `ghes_estatus_cached()`, `ghes_estatus_cache_add()`; core status paths `ghes_read_estatus()`, `ghes_clear_estatus()`, `ghes_proc()`, `ghes_do_proc()`; vendor-notifier API; CXL deferred work FIFOs; SEA/NMI/SDEI-specific enqueue paths.
- Dependencies: ACPI HEST/GHES/CPER helpers, AER, ras/event logging, memory failure handling, fixed mappings, irq_work, gen_pool, kfifo, notifier chains, CXL event/protocol helpers, architecture-specific hooks.
- Integration role: each HEST generic error source becomes a platform device handled here; the driver reads CPER records from firmware memory, prints/throttles them, routes standard sections to subsystem handlers, and defers unsafe work out of NMI-like contexts.
- Risks: concurrency is complex. There are multiple notification domains, RCU-managed source lists, pooled buffers shared with deferred work and dedup caches, and different execution rules for IRQ vs NMI-like contexts. Firmware corruption is contained with repeated size/header checks, but bad records can still cause dropped reporting.
- Study notes: the two major control flows are direct processing (`ghes_proc()`) for sleep-safe contexts and spool-then-irq_work processing for NMI/SEA/SDEI. Also note the explicit separation between standard section handling and deferred non-standard/vendor notification delivery.
