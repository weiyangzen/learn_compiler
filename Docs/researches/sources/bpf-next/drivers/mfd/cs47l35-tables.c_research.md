# Research: sources/bpf-next/drivers/mfd/cs47l35-tables.c

Source group: `group-002287-ef47f359f03f`
Grouped report: `Docs/researches/groups/group-002287-ef47f359f03f_research.md`

## `sources/bpf-next/drivers/mfd/cs47l35-tables.c`

Defines CS47L35 regmap metadata for the Madera subsystem: a small silicon patch (`cs47l35_reva_16_patch`), a large 16-bit reset/default register table (`cs47l35_reg_default`), register classification helpers, and four exported `regmap_config` objects for 16-bit/32-bit access over SPI and I2C.

- Important symbols: `cs47l35_patch()` applies the 16-bit patch through `regmap_register_patch()` and logs failures with `dev_err()`. `cs47l35_is_adsp_memory()` marks large DSP memory windows as valid 32-bit register space. `cs47l35_16bit_*` and `cs47l35_32bit_*` readable/volatile predicates define what regmap may cache or read.
- Configuration details: 16-bit configs use `reg_bits = 32`, big-endian register/value formatting, `REGCACHE_MAPLE`, `max_register = 0x1b00`, and preload `cs47l35_reg_default`. SPI variants add `pad_bits = 16`. 32-bit configs use `reg_stride = 2`, `val_bits = 32`, `max_register = MADERA_DSP3_SCRATCH_2`, and no default table.
- Dependencies: relies on Linux `regmap`, device logging, and many `MADERA_*`/`CS47L35_*` register constants from `<linux/mfd/madera/*.h>` plus local `"madera.h"`. The file assumes a `struct madera` with `regmap`, `dev`, and revision-independent patch behavior.
- Integration role: this is an exported data/utility module rather than a standalone driver. Other CS47L35/Madera probe code can import the `regmap_config` definitions and call `cs47l35_patch()` during bring-up to initialize the codec and attach the correct bus-specific regmap.
- Risks: the giant switch statements and defaults table are hand-maintained and easy to desynchronize from hardware docs. Visible comment/address mismatches (for example `0x2c6` commented as `0x2c5`, and repeated `R1672/R1673` comments in the OUT1RMIX block) suggest documentation drift risk. Misclassifying a volatile register as cacheable, or omitting a readable register, would produce subtle runtime failures.
- Study notes: the structure is “defaults + access policy + bus configs.” The clearest way to understand behavior is to compare the three layers: default values, readable ranges, and volatile ranges. The ADSP memory helper is the key bridge between normal control registers and DSP program/data space.
