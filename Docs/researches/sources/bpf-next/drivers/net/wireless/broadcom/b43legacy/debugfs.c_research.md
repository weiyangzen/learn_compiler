# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/debugfs.c

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/debugfs.c`
Purpose: debugfs frontend exposing low-level state and restart hooks for `b43legacy`.  
Important symbols/configuration: generic `b43legacy_debugfs_fops` dispatcher, per-file readers/writers (`tsf`, `ucode_regs`, `shm`, `txstat`, `restart`), dynamic debug booleans, and TX status ring logging through `b43legacy_debugfs_log_txstat()`.  
Dependencies/integration: depends on driver mutex/IRQ locking discipline from `b43legacy.h`, SHM/TSF helpers from `main.c`, and TX status structs from `xmit.h`; integrates with module init/exit via root debugfs directory management.  
Risks/study notes: read paths cache generated output in per-file buffers and free on EOF; some files require IRQ lock because they touch live MMIO/SHM; restart writes directly schedule controller reset, so this is an operational control surface in debug builds.
