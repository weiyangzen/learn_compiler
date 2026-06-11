# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-dbg-defs.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-dbg-defs.h`
- Purpose: register definition header for the `CVMX_DBG_DATA` CSR and its family-specific field layouts.
- Important symbols: `CVMX_DBG_DATA` is a fixed MMIO address; `union cvmx_dbg_data` exposes generic `.s` plus chip variants `cn30xx`, `cn38xx`, `cn58xx` with fields such as `data`, `dsel_ext`, `c_mul`, `pll_mul`, `d_mul`, `dclk_mul2`, `cclk_div2`, `rem`.
- Dependencies/integration: depends on `CVMX_ADD_IO_SEG` and endianness selection via `__BIG_ENDIAN_BITFIELD`; intended for direct CSR reads/writes elsewhere.
- Risks/study notes: same register address has different valid bit interpretations by family, so callers must select the correct union view; this file provides no accessor helpers or model checks.
