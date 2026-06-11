# Research: sources/bpf-next/drivers/media/pci/ttpci/budget.h

Source group: `group-002176-c2606fb14a47`
Grouped report: `Docs/researches/groups/group-002176-c2606fb14a47_research.md`

## `sources/bpf-next/drivers/media/pci/ttpci/budget.h`
- Purpose: shared public header for the budget driver family.
- Important symbols/config: `budget_debug` and `dprintk`; `TS_SIZE`; `struct budget_info`; `struct budget` holding DVB, I2C, DMA buffer/page-table, work items, demux/frontend state, locks, and frontend hook state; card type enums (`BUDGET_*`); `MAKE_BUDGET_INFO` helper macro.
- Dependencies: DVB core headers, Linux module/workqueue/mutex headers, SAA7146 driver interface.
- Integration role: defines the ABI between `budget-core.c`, `budget.c`, and other sibling drivers using the exported `ttpci_budget_*` functions.
- Risks: several helper macros assume local symbol names (`budget_extension` via `MAKE_BUDGET_INFO`); `struct budget` includes fields like `fidb_bh_work` that are not used in the visible subset, so consumers need external context.
- Study notes: the struct cleanly separates shared transport capture state (`grabbing`, `pt`, `ttbp`, `feeding`) from DVB registration state (`demux`, `dmxdev`, `dvb_adapter`, `dvb_frontend`).
