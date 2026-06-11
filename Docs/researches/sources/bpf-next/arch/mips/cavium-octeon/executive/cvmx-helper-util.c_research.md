# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-util.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-util.c`
- Purpose: shared utility functions for helper mode naming, RED setup, GMX common port configuration, and IPD-port numbering conversions.
- Important symbols: `cvmx_helper_interface_mode_to_string()`; `cvmx_helper_setup_red()` and private queue helper program IPD RED thresholds; `__cvmx_helper_setup_gmx()` sets GMX/PKO port counts and TX thresholds; `cvmx_helper_get_ipd_port()`, `_get_interface_num()`, `_get_interface_index_num()` encode fixed IPD numbering.
- Dependencies/integration: called broadly by interface-specific helper code and initialization paths.
- Risks: port-number mappings are hard-coded and central; GMX threshold logic depends on model and port count; RED setup assumes queue/page-count semantics from this hardware generation.
