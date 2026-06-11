# Research: sources/bpf-next/sound/soc/codecs/cs48l32-tables.c

Source group: `group-004282-d09d37e3ec66`
Grouped report: `Docs/researches/groups/group-004282-d09d37e3ec66_research.md`

## `sources/bpf-next/sound/soc/codecs/cs48l32-tables.c`
- Purpose: regmap support file for CS48L32. It defines the silicon patch, default register cache image, readable/volatile/precious register classification, and SPI regmap construction.
- Important symbols/configuration: `cs48l32_reva_patch[]` is a 3-register patch applied by `cs48l32_apply_patch()`. `cs48l32_reg_default[]` is the large reset/default image used by `REGCACHE_MAPLE`. `cs48l32_regmap` is 32-bit big-endian register/value format with 4-byte stride and `max_register = CS48L32_DSP1_PMEM_LAST`.
- Dependencies: depends on public hardware register headers (`sound/cs48l32_registers.h`, `sound/cs48l32.h`) plus the private `cs48l32.h`. `cs48l32_create_regmap()` uses `devm_regmap_init_spi()`, so this file is transport-specific to SPI.
- Integration role: centralizes the hardware register ABI for the main codec driver; probe/runtime PM logic in `cs48l32.c` relies on these readable/volatile/precious decisions for safe cache sync and DSP memory access.
- Risks/study notes: the readable/volatile switch statements and default table are hand-maintained and must stay exactly aligned with the silicon register header. The `precious` classification is important: packed DSP memory ranges are intentionally shielded from regmap debugfs reads because the bus bridge requires aligned block access.
