# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-interrupt-rsl.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-interrupt-rsl.c`
- Purpose: higher-level interrupt enable helpers for ASX/GMX blocks on RSL interrupt paths.
- Important symbols: `__cvmx_interrupt_asxx_enable()` enables TX push/pop/overflow per port mask; `__cvmx_interrupt_gmxx_enable()` derives port count from interface mode/model, enables GMX TX interrupts, and delegates RX mask setup per port to `__cvmx_interrupt_gmxx_rxx_int_en_enable()`.
- Dependencies/integration: invoked by RGMII/SGMII/SPI/XAUI enable paths after port setup.
- Risks/study notes: port-count derivation duplicates mode knowledge and must stay aligned with helper probe logic.
