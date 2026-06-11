# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-rgmii.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-rgmii.c`
- Purpose: RGMII/GMII/MII probe, enable, internal loopback, link read, and link reconfiguration.
- Important symbols: `__cvmx_helper_rgmii_probe()` derives port count from `GMXX_INF_MODE` and model; `cvmx_helper_rgmii_internal_loopback()` forces a port into internal loopback; `__cvmx_helper_rgmii_enable()` configures ASX/GMX clocks, pause timing, errata workarounds, and enables ports/interrupts; `__cvmx_helper_rgmii_link_get()` and `_link_set()` bridge board-level link info into GMX/PKO/ASX state updates.
- Dependencies/integration: heavy use of GMX/ASX/PKO/NPI debug CSRs and generic helper callbacks like `__cvmx_helper_setup_gmx()`, `__cvmx_interrupt_*`.
- Risks: link reconfiguration is intrusive, temporarily disabling RX, PKO queues, and backpressure; numerous model/pass-specific branches and an explicit GMX lockup risk if idle polling fails; simulator path short-circuits real behavior.
