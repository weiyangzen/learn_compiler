# Research: sources/bpf-next/drivers/nvmem/vf610-ocotp.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/vf610-ocotp.c`
VF610 OCOTP reader using a sparse table from register-space offsets to logical fuse addresses and explicit timing register programming based on the clock rate. `vf610_ocotp_read()` loops in 4-byte units, translates offsets via `vf610_get_fuse_address()`, waits for controller idle, triggers `READ_FUSE`, and returns `READ_FUSE_DATA`; probe computes timing once and exposes a 4-byte-stride NVMEM region. Visible risk: the read path only treats `fuse_addr > 0` as valid, so the mapping entry `{0x400, 0x00}` is skipped and offset `0x400` can never be read through this logic.
