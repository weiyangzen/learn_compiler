# Research: sources/bpf-next/drivers/s390/char/sclp_early_core.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_early_core.c`
- Purpose: lowest-level early SCLP implementation for pre-init commands, early printk, early SCP info retrieval, and storage-layout discovery.
- Important symbols: preserved early buffer `sclp_early_sccb`, `sclp_early_cmd()`, `sclp_early_wait_irq()`, early console printers (`sclp_early_print_lm()` / `_vt220()`), `sclp_early_set_event_mask()`, `sclp_early_read_info()`, and storage-info walk `sclp_early_read_storage_info()`.
- Dependencies/integration: operates before the full SCLP core is initialized; uses lowcore/PSW/ctlreg manipulation directly and later seeds global state used by `sclp_early.c`.
- Risks: tight assumptions about page alignment, sub-2G buffers, and exclusive control of service-signal interrupts; early print paths ignore most failures by design.
- Study notes: compatibility fallback for 4-byte event masks is handled here first; storage-info enumeration may clear `physmem_info.range_count` on failure after partial progress.
