# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-gmxx-defs.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-gmxx-defs.h`
- Purpose: large GMX MAC register definition header for interface/port configuration, RX/TX interrupts, frame filtering, HG2/XAUI controls, and port counts across many Octeon families.
- Important symbols: many family-aware inline address calculators (`CVMX_GMXX_INF_MODE`, `PRTX_CFG`, `RXX_*`, `TXX_*`, `TX_INT_*`, `RX_XAUI_CTL`, etc.) plus `__cvmx_interrupt_gmxx_enable(int interface)` declaration; unions describe interface mode, port config, RX/TX status, interrupts, backpressure override, SPI/XAUI controls, and more.
- Dependencies/integration: relies on `cvmx_get_octeon_family()`, `OCTEON_*` family masks, `CVMX_ADD_IO_SEG`, and endianness macros; meant to be consumed by helper enable/link code for RGMII/SGMII/SPI/XAUI.
- Integration role: this is the register ABI for GMX-based packet interfaces, providing both address selection and bitfield decoding for configuration and error handling.
- Risks/study notes: the file is strongly model-dependent; many address strides change with family and many unions have per-model layouts, so it should be read alongside the specific interface helper code using it; direct macro usage with wrong `block_id`/`offset` assumptions could target a different port/register bank.
