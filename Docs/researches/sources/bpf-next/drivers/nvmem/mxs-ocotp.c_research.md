# Research: sources/bpf-next/drivers/nvmem/mxs-ocotp.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/mxs-ocotp.c`
Purpose: read-only MXS/i.MX23/i.MX28 OCOTP provider.

Important symbols: `mxs_ocotp_wait()` polls controller busy/error bits; `mxs_ocotp_read()` opens banks for read, delays briefly, returns real values only from data registers at 16-byte strides, and zeros non-data offsets.

Dependencies/integration: MMIO + clock-backed platform driver with SoC-specific total sizes. Registers `mxs-ocotp` with `stride = 16`, `word_size = 4`.

Risks/study notes: logical NVMEM space includes holes that read as zero because only every 16-byte slot is data-bearing. Clock is prepared once at probe and enabled per access.
