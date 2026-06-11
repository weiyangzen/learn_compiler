# Research: sources/bpf-next/drivers/nvmem/sc27xx-efuse.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/sc27xx-efuse.c`
Spreadtrum SC27xx PMIC eFuse reader built on parent regmap plus a hardware spinlock because the controller is shared across subsystems. Important flow is `sc27xx_efuse_lock()`/`unlock()`, `sc27xx_efuse_poll_status()`, and `sc27xx_efuse_read()` which enables the module, waits for standby, selects a 2-byte block, starts the read, polls `RD_DONE`, reads `DATA_RD`, clears the done bit, then disables the module. Risks/study notes: variant data only changes the module-enable register address, and the bounds check uses `blk_index > SC27XX_EFUSE_BLOCK_MAX`, which visibly permits index `32` even though valid blocks appear to be `0..31`.
