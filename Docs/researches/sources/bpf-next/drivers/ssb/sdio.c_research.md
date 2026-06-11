# Research: sources/bpf-next/drivers/ssb/sdio.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/ssb/sdio.c`
SDIO hostbus backend analogous to `pcmcia.c`: programs the backplane window through `SBSDIO_FUNC1_SBADDR*`, exposes `ssb_sdio_ops`, supports enumeration helpers, and parses SDIO CIS tuples into `ssb_sprom` / `ssb_boardinfo`. It depends on MMC/SDIO host-claiming and transfer APIs, and uses `bus->sdio_sbaddr` as the core/window cache. Notable behavior is default-value-on-error reads, optional `SSB_QUIRK_SDIO_READ_AFTER_WRITE32`, and invariants parsing from the linked tuple list rather than explicit SPROM access.
