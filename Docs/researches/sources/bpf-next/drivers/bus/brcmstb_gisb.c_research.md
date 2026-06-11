# Research: sources/bpf-next/drivers/bus/brcmstb_gisb.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/brcmstb_gisb.c`
- Purpose: Broadcom STB GISB arbiter error/timeout/breakpoint handler with sysfs timeout control, panic/die diagnostics, and optional MIPS bus-error integration.
- Important symbols/config: per-SoC register offset tables; `struct brcmstb_gisb_arb_device`; `gisb_read/write`; `brcmstb_gisb_arb_decode_addr()` formats captured fault data; IRQ handlers for timeout/TEA/breakpoint; sysfs attribute `gisb_arb_timeout`.
- Dependencies/integration: platform driver with OF match data; uses notifier chains for panic/die and optional `mips_set_be_handler`; maintains a global list of arbiters to dump on fatal events.
- Risks/study notes: correctness depends on SoC-specific offset tables and optional high-address/master registers; breakpoint handler clears via `ARB_ERR_CAP_CLR`, which is notable and worth double-checking against hardware docs.
