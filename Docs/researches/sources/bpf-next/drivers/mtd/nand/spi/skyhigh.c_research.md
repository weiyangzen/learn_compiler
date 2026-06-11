# Research: sources/bpf-next/drivers/mtd/nand/spi/skyhigh.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/skyhigh.c`
- Purpose/integration: SkyHigh (`0x01`) support for several S35ML parts, all marked `SPINAND_NO_RAW_ACCESS`, with hidden ECC bytes and a vendor init that primes `REG_BLOCK_LOCK` with `SKYHIGH_CONFIG_PROTECT_EN`.
- Dependencies/risks/study: integration relies on core fallback paths when raw access is unsupported (`isbad`/`markbad` retry with ECC-enabled modes); ECC requirement is unusual (`6` bits per `32` bytes), so upper-layer assumptions about common `512`-byte steps should be checked elsewhere.
