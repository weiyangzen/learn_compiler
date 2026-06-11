# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-xaui.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-xaui.c`
- Purpose: XAUI probe, enable sequence, and link management, including HiGig2 virtual-port support.
- Important symbols: `__cvmx_helper_xaui_enumerate()` returns 16 logical ports when HiGig2 TX is enabled, else 1; `__cvmx_helper_xaui_probe()` enables interface mode and maps 16 PKO ports to one XAUI endpoint for backpressure; `__cvmx_helper_xaui_enable()` performs a detailed PCS/GMX reset-and-wait sequence; `_link_get()` checks TX/RX/PCS health; `_link_set()` re-enables the interface if needed.
- Dependencies/integration: uses PCSXX/GMXX/PKO registers and generic interrupt helpers.
- Risks: bring-up is timeout-heavy and model-quirky; CN66XX/CN68XX skip a reset step due to hangs; logical port virtualization hides a single hardware endpoint behind many PKO ports.
