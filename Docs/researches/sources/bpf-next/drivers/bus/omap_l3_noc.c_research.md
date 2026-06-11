# Research: sources/bpf-next/drivers/bus/omap_l3_noc.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/omap_l3_noc.c`
- Purpose: OMAP4/5/DRA7/AM4372 L3 NoC error interrupt handler. It decodes target/master information from L3 error logs, prints diagnostics, clears or masks offending sources, and restores mask state after resume.
- Important symbols: `l3_handle_target()`, `l3_interrupt_handler()`, `omap_l3_probe()`, `l3_resume_noirq()`, `l3_noc_match[]`, and `struct omap_l3` data copied from match-table `.data`.
- Dependencies/integration: depends directly on the static topology tables in `omap_l3_noc.h`; integrates as a platform driver with two IRQs, multiple MMIO resources, DT matching, and optional sleep PM restore.
- Risks/study notes: interrupt masking looks inconsistent with naming in `l3_interrupt_handler()` because `mask_app_bits`/`mask_dbg_bits` are used on the opposite `inttype` branch; `static struct omap_l3 *l3` inside probe is unnecessary shared state; the driver escalates with `WARN(true, ...)`, so noisy or undocumented boot-time conditions can become persistent warnings.
