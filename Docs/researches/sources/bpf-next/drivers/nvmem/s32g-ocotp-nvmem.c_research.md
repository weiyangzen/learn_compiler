# Research: sources/bpf-next/drivers/nvmem/s32g-ocotp-nvmem.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/s32g-ocotp-nvmem.c`
Minimal NXP S32G OCOTP provider exposing a MMIO fuse range with hardcoded keepout holes. `s32g_ocotp_read()` copies only whole `u32` words via `ioread32()`, and `s32g_ocotp_nvmem_config` marks the device read-only with `word_size = 4` plus multiple inaccessible regions in `s32g_keepouts[]`. Risk/study note: any non-word tail bytes are silently ignored by the read loop, so correctness depends on callers respecting the 4-byte contract enforced by the NVMEM core.
