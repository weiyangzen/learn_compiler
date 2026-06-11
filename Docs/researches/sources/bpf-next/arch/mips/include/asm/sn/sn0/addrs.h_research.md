# Research: sources/bpf-next/arch/mips/include/asm/sn/sn0/addrs.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/addrs.h`
- Purpose: SN0/IP27-specific node-addressing constants, window sizes, PROM memory map, and fixed addresses for low-level firmware vectors and buffers.
- Important symbols: node-size/NASID geometry, `NODE_SWIN_BASE`, big-window helpers, PROM vector addresses like `IP27PROM_*`, and special low-memory areas such as `CACHE_ERR_EFRAME`.
- Integration: specializes the generic SN address layer for SN0 hub systems and is included by many other SN0 headers.
- Risks/study notes: many definitions are build-mode dependent (`CONFIG_SGI_SN_N_MODE`, `PROM`, workaround macros). `BWIN_SIZE` uses `1 << BWIN_SIZE_BITS`, which looks suspicious against the accompanying “size bits” naming and deserves verification if used algebraically.
