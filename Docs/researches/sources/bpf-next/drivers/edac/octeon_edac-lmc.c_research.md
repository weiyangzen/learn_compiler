# Research: sources/bpf-next/drivers/edac/octeon_edac-lmc.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/octeon_edac-lmc.c`
- Purpose: Octeon DRAM memory-controller EDAC driver with polling-based ECC reporting and sysfs-assisted software injection for OCTEON II.
- Important symbols/config:
  - Private state `struct octeon_lmc_pvt` stores synthetic injection parameters.
  - `octeon_lmc_edac_poll()` handles OCTEON1 using `CVMX_LMCX_MEM_CFG0`.
  - `octeon_lmc_edac_poll_o2()` handles OCTEON II using `CVMX_LMCX_INT`, optionally fabricating `FADR` fields from sysfs injection state.
  - `TEMPLATE_SHOW/STORE` macros generate sysfs controls for `inject`, `dimm`, `rank`, `bank`, `row`, `col`; `error_type` uses string values `single`/`double`.
  - Probe disables hardware interrupt enable bits and registers the MC with `octeon_dev_groups`.
- Dependencies: Octeon CSR headers, EDAC MC core, platform driver framework.
- Integration role: platform driver `octeon_lmc_edac` for per-controller memory error reporting, with sysfs knobs primarily for exercising decode/reporting paths.
- Risks:
  - Sysfs parsers accept only inputs starting with a digit in template stores; invalid input returns `0` rather than `-EINVAL`.
  - Injection is software-simulated in polling logic rather than hardware-triggered.
  - Probe for OCTEON II reads/writes `CVMX_LMCX_MEM_CFG0` into a `cvmx_lmcx_int_en` union, which is easy to misread and worth checking against hardware docs.
- Study notes: the sysfs injection path is tightly coupled to the poller, not a generic EDAC injection framework.
