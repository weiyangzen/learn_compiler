# Research: sources/bpf-next/include/linux/hw_random.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/hw_random.h`
Purpose: interface for hardware RNG drivers registered with the kernel hwrng framework. Important symbols: `struct hwrng` with old single-word callbacks (`data_present`, `data_read`) and newer bulk `read`, plus `hwrng_register()/unregister()`, devm variants, and cooperative delay helpers `hwrng_msleep()/yield()`. Dependencies/integration: depends on kref/completion/workqueue infrastructure for internal lifetime management; drivers fill this struct and register it so the core can source entropy/data from hardware. Risks/study notes: `read` is the modern path and buffer guarantees are documented here; `quality` is entropy-per-1024-bits, so incorrect values distort trust in the source; internal fields at the end are framework-owned and not driver ABI.
