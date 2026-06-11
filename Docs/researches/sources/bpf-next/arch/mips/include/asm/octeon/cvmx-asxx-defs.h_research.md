# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-asxx-defs.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-asxx-defs.h`
Purpose: register definitions for the Octeon ASX/ASXX interface block, covering per-port enables, timing, loopback, wake-on-LAN, and drive compensation.

Important symbols/configuration:
- `CVMX_ASXX_*` macros compute MMIO addresses by `block_id` and sometimes per-port `offset`.
- Declares `__cvmx_interrupt_asxx_enable(int block)`.
- `union cvmx_asxx_*` types define register layouts, again with chip-specific variants (`cn30xx`, `cn38xx`, `cn50xx`, `cn58xx`).

Dependencies:
- Depends on `CVMX_ADD_IO_SEG()` and standard integer types.

Integration role:
- Used by Octeon network/PHY support to control RX/TX port enables, timing skew, reload/compensation settings, and WOL state.

Risks:
- Address computation mixes block-level and port-level indexing; off-by-one or wrong block selection would program the wrong MAC slice.
- Model-specific union variants matter for field widths such as `prt_en`, `mark`, and compensation controls.

Study notes:
- Compare with `cvmx-agl-defs.h`: `asxx` is more about interface-side tuning and enablement, not full GMX packet accounting.
