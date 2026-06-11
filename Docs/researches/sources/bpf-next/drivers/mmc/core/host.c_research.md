# Research: sources/bpf-next/drivers/mmc/core/host.c

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/host.c`
- Purpose: MMC host object lifecycle, host class registration, retuning state machine, DT/property parsing, voltage-range parsing, and host add/remove orchestration.
- Important symbols: class `mmc_host_class`, retune helpers like `mmc_retune_enable()`/`mmc_retune()`, DT parsers `mmc_of_parse()` and `mmc_of_parse_voltage()`, allocators `mmc_alloc_host()`/`devm_mmc_alloc_host()`, and `mmc_add_host()`/`mmc_remove_host()`.
- Dependencies/config: uses OF/device properties, slot GPIO, pwrseq, debugfs, runtime PM, LED triggers, and IDA/alias numbering.
- Integration role: host drivers call into this file to obtain a standardized `struct mmc_host`, parse common firmware properties, validate capabilities, register the class device, and kick off scanning.
- Risks/study notes: host capability bits are normalized here, sometimes by dropping unsupported modes instead of failing; retuning logic is central and interacts with request paths in `core.c` and `block.c`. Start with `mmc_alloc_host()`, `mmc_of_parse()`, and `mmc_add_host()`.
