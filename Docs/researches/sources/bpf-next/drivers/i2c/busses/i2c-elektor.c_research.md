# Research: sources/bpf-next/drivers/i2c/busses/i2c-elektor.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-elektor.c`
- Purpose: ISA/mmapped front-end for PCF8584-style adapters, delegating protocol sequencing to `i2c-algo-pcf`.
- Important symbols/configuration: module parameters `base`, `irq`, `clock`, `own`, `mmapped`; `pcf_isa_setbyte/getbyte/waitforpin()` implement the low-level hooks expected by `struct i2c_algo_pcf_data`.
- Dependencies: ISA resource management, optional PCI-based Alpha autodetection, `i2c-algo-pcf`, and raw I/O/MMIO accessors.
- Integration role: legacy adapter shim that registers one global `i2c_adapter` backed by the generic PCF algorithm.
- Risks: explicitly single-device/global design; interrupt wait logic uses one global waitqueue/pending flag; Alpha-specific probing mutates default configuration at runtime; this is legacy bus glue, so portability and concurrency expectations are low.
