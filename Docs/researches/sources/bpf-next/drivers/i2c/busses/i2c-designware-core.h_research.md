# Research: sources/bpf-next/drivers/i2c/busses/i2c-designware-core.h

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-core.h`
- Purpose: internal contract for the DW driver family: register offsets, bit definitions, model/access flags, shared state struct, and exported helper prototypes.
- Important symbols/configuration: `struct dw_i2c_dev` is the cross-file ABI, carrying hardware resources, timing fields, FIFO depths, runtime state, lock hooks, PM/recovery data, and functionality bits; `ACCESS_*` and `MODEL_*` flags drive transport quirks such as polling mode, interrupt masking, arbitration semaphores, and AMD/Wangxun models.
- Dependencies: Linux I2C core, regmap, PM, and optional slave support.
- Integration role: every DW source file in this group consumes or populates this struct and these constants.
- Risks/study notes: changes here are high blast-radius because inline helpers like `__i2c_dw_write_intr_mask()` encode polling-vs-IRQ behavior; `DW_IC_DEFAULT_FUNCTIONALITY` and `struct dw_i2c_dev` fields are the quickest entry points for understanding which features a frontend enables.
