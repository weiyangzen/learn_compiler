# Research: sources/bpf-next/drivers/nvmem/rcar-efuse.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/rcar-efuse.c`
Read-only Renesas R-Car OTP/eFuse provider backed by MMIO plus runtime PM. `struct rcar_fuse_data` encodes per-SoC bank and accessible window, `keepouts[]` explicitly hide non-user regions, and `rcar_fuse_reg_read()` uses `__ioread32_copy()` after `pm_runtime_resume_and_get()`. Integration is via `of_match_table` data for V3U/S4/V4H/V4M; study note: `word_size = stride = 4` means the interface assumes aligned 32-bit accesses.
