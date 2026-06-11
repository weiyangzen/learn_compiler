# Research: sources/bpf-next/drivers/firmware/tegra/bpmp-debugfs.c

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/tegra/bpmp-debugfs.c`
- Purpose: mirrors BPMP firmware debugfs entries into Linux debugfs using either in-band MRQ transactions (`MRQ_DEBUG`) or DMA-backed shared-memory transactions (`MRQ_DEBUGFS`).
- Important symbols: local `seqbuf` parses firmware directory encodings; `get_filename()` maps a Linux debugfs path back to BPMP-relative names; `mrq_debug_*()` implement open/read/write/close for in-band transport; `mrq_debugfs_*()` implement DMA address based read/write/dumpdir for shared-memory transport; `tegra_bpmp_init_debugfs()` selects the supported ABI and populates `/sys/kernel/debug/bpmp/debug`.
- Dependencies/integration: depends on `tegra_bpmp_transfer()`, BPMP ABI structs/macros, debugfs, DMA32 coherent buffers, and the core BPMP capability query `tegra_bpmp_mrq_is_supported()`.
- Risks/study notes: buffer sizes are fixed (`256`, `16K`, `128K`, `512K`) and may reject or truncate larger firmware trees/files; MRQ_DEBUGFS requests cast DMA addresses to `u32`, so the ABI is explicitly 32-bit-address oriented; `mrq_debug_write()` overwrites earlier write-loop errors with close status, which can mask the original failure.
