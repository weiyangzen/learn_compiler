# Research: sources/bpf-next/drivers/nvmem/zynqmp_nvmem.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/zynqmp_nvmem.c`
ZynqMP firmware-backed NVMEM driver multiplexing SoC revision reads and eFuse accesses through platform-management firmware. `zynqmp_efuse_access()` builds a DMA-coherent command descriptor plus data buffer for `zynqmp_pm_efuse_access()`, enforces 32-bit alignment, and applies special PUF user-fuse write restrictions; `zynqmp_nvmem_read()` treats `0x0` as silicon revision, `0xC..0x17F` as eFuse space, and fills gaps with `0xDEADBEEF`. Risks/study notes: sparse offsets are part of the ABI here, and the default “gap” case writes a `u32` regardless of requested `bytes`, which is visibly unsafe for sub-word reads.
