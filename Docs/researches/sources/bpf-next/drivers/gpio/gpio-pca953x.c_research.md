# Research: sources/bpf-next/drivers/gpio/gpio-pca953x.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-pca953x.c`
This is the unified I2C expander driver for many PCA953x/PCA957x/PCAL/TCA6418-class parts, with model selection encoded in `driver_data` flags (`PCA953X_TYPE`, `PCA957X_TYPE`, `PCAL653X_TYPE`, `TCA6418_TYPE`, `PCA_INT`, `PCA_PCAL`). Core mechanisms include variant-specific register calculators/checkers (`recalc_addr`, `check_reg`), special TCA6418 bit-order handling in `pca953x_get_bit_mask()`, regmap with optional auto-increment, bitmap-based multi-bank I/O, optional PCAL pull configuration, threaded parent IRQ fan-out, and PM save/restore via regcache and a regulator. Integration is strong but intricate: many paths branch on chip type, and visible risks include silent desynchronization when IRQ programming helpers ignore intermediate regmap errors, plus `pca953x_resume()` logging regulator-enable failure but returning success (`0`) instead of the actual error.
