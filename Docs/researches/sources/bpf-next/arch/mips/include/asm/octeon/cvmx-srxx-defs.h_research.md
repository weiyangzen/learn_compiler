# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-srxx-defs.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-srxx-defs.h`
Purpose: receive-side SPI4 CSR definitions. Important symbols: `CVMX_SRXX_*` macros and unions for `com_ctl`, `ign_rx_full`, `spi4_calx`, `spi4_stat`, and software tick injection/control registers.

Dependencies/integration: used by SPI receive-path bring-up and diagnostics, paired conceptually with `cvmx-spxx-defs.h` and `cvmx-stxx-defs.h`. Risks/study notes: calendar and software tick fields are protocol-facing configuration, so parity/layout mistakes can break framing or simulation/testing flows.
