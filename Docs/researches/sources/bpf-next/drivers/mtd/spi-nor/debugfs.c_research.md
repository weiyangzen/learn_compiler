# Research: sources/bpf-next/drivers/mtd/spi-nor/debugfs.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/debugfs.c`
- Purpose: exposes runtime SPI NOR state through debugfs for inspection of resolved parameters, flags, protocols, erase maps, and advertised capabilities.
- Important symbols/config: `spi_nor_params_show()` prints chosen opcodes/protocols/erase map; `spi_nor_capabilities_show()` lists flash-supported read/program modes from `params->hwcaps`; `snor_f_names[]` mirrors `enum spi_nor_option_flags`; root directory is `spi-nor`.
- Dependencies: debugfs, seq_file helpers, `core.h`, and the hwcap-to-command helpers from the core.
- Integration role: post-probe observability layer attached by `spi_nor_debugfs_register()` in `spi_nor_probe()`.
- Risks: flag-name table must stay synchronized with `core.h`; it currently omits `SNOR_F_SWAP16`, so some flags may print as raw bit positions. Output reflects resolved runtime state, so misreads here usually indicate earlier probe/setup issues rather than local logic.
- Study notes: useful for validating SFDP/fixup effects in practice, especially selected protocols, command opcodes, and non-uniform erase region layout.
