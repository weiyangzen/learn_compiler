# Research: sources/bpf-next/drivers/i2c/busses/i2c-nomadik.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-nomadik.c`
- Purpose: AMBA I2C master driver for Nomadik/Ux500 IP, extended for Mobileye EyeQ5/EyeQ6H quirks. Core state lives in `struct nmk_i2c_dev`, with per-message state in `struct i2c_nmk_client`.
- Key symbols/config: register bitfield model (`I2C_CR`, `I2C_MCR`, `I2C_SR`, IRQ bits), `load_i2c_mcr_reg()`, `setup_i2c_controller()`, `read_i2c()/write_i2c()`, and `i2c_irq_handler()` implement FIFO-threshold, interrupt-driven transfers. OF properties: `clock-frequency`, `i2c-transfer-timeout-us`, and EyeQ5-only `mobileye,olb`.
- Dependencies/integration/risk: plugs into AMBA + `i2c_algorithm`, runtime PM, pinctrl, clk, and optional syscon/regmap for EyeQ5 speed programming. Important quirks are `has_32b_bus` access width handling and `vendor->has_mtdws`. Risk areas: timeout-heavy FIFO flush/init paths, partial-transfer error recovery via `init_hw()`, guessed FIFO depths in `vendor_*`, and complex repeated-start behavior tied to `MTDWS`.
