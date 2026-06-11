# Research: sources/bpf-next/drivers/nvmem/jz4780-efuse.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/jz4780-efuse.c`
Purpose: read-only JZ4780 eFuse provider using regmap and hardware read strobes.

Important symbols: `jz4780_efuse_read()` reads in fixed 32-byte windows by programming control register address/length and polling `EFUSTATE_RD_DONE`; probe computes timing fields `rd_adj` and `rd_strobe` from the efuse clock and programs `JZ_EFUCFG`.

Dependencies/integration: MMIO via regmap, clock handling, OF platform driver, NVMEM registration with byte stride.

Risks/study notes: the driver keeps the clock enabled for device lifetime via a managed action, not per read. Read granularity is internally chunked to 32 bytes to match hardware and simplify the implementation.
