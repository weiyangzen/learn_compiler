# Research: sources/bpf-next/drivers/nvmem/sprd-efuse.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/sprd-efuse.c`
Spreadtrum AP eFuse driver supporting both reads and programming, with power sequencing, hwspinlock arbitration, and optional “double data” mode from variant data. Reads translate byte offsets into block index plus intra-word shift, while writes call `sprd_efuse_raw_prog()` after deciding whether a full-word write should lock the block against future programming. Risks/study notes: `sprd_efuse_write()` passes raw byte `offset` to `sprd_efuse_raw_prog()` even though the read path translates to block index, which looks like a real block-address bug, and partial writes do not read-modify-write the untouched bytes before programming.
