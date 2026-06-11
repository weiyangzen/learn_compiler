# Research: sources/bpf-next/drivers/soc/atmel/sfr.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/atmel/sfr.c`
- Purpose: exposes the SAMA5 SFR serial-number registers as a read-only NVMEM provider and seeds kernel randomness with that serial data.
- Important symbols: `atmel_sfr_read()`, `atmel_sfr_nvmem_config`, `atmel_sfr_probe()`, constants `SFR_SN0` and `SFR_SN_SIZE`.
- Dependencies/config: syscon regmap on the device node, NVMEM framework, randomness API.
- Integration role: hardware-identity helper service for other kernel/userspace consumers via NVMEM.
- Risks: `bytes / 4` is passed to `regmap_bulk_read()`, so callers rely on 32-bit aligned NVMEM access parameters from the fixed config.
- Study notes: serial data is not parsed here; it is just exposed verbatim and also fed into entropy.
