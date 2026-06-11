# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-config.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-config.h`
- Purpose: board/platform configuration header that fixes Octeon SDK defaults for packet I/O queues, FPA pools, FAU register allocation, scratchpad usage, IPD helper behavior, and input tagging policy.
- Important symbols/configuration: PKO queue counts are all `1` per port/device class; FPA pool sizes define pool 0 for packets, 1 for WQEs, 2 for PKO output buffers; `CVMX_FAU_REG_*_START/END` enums build a byte-addressed allocation map; `CVMX_HELPER_FIRST_MBUFF_SKIP` is `184`, `NOT_FIRST` is `0`, `ENABLE_BACK_PRESSURE` is `1`, `ENABLE_IPD` is `0`, and input tag type is `CVMX_POW_TAG_TYPE_ORDERED`.
- Dependencies/integration: this file is pulled into helper APIs and low-level allocation code; it references symbols not defined here such as `CVMX_CACHE_LINE_SIZE`, `CVMX_HELPER_PKO_MAX_PORTS_INTERFACE*`, `CVMX_POW_TAG_TYPE_ORDERED`, and `CVMX_PIP_PORT_CFG_MODE_SKIPL2`.
- Integration role: acts as compile-time policy glue between generic helper code and a specific Octeon deployment, especially for pool sizing and packet pipeline defaults.
- Risks/study notes: many values are tightly hardware-coupled and silent misconfiguration would surface as buffer exhaustion, malformed packet layout, or wrong tag behavior; several FAU enums currently allocate zero entries, so downstream code must treat `*_AVAIL_BASE` as the real expansion point.
