# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper.c`
- Purpose: top-level Octeon packet I/O orchestration across interface detection, IPD/PIP setup, PKO setup, hardware enable, and runtime link access.
- Important symbols: `interface_port_count[]`; mode detection stack `cvmx_helper_interface_get_mode()` plus chip-specific helpers; `cvmx_helper_interface_enumerate()/probe()` dispatch to per-interface helpers; `__cvmx_helper_port_setup_ipd()`, `__cvmx_helper_interface_setup_ipd()`, `__cvmx_helper_interface_setup_pko()`, and global setup helpers configure packet classification/output; `cvmx_helper_initialize_packet_io_global()` is the main init sequence; `cvmx_helper_ipd_and_packet_input_enable()` enables data path; `cvmx_helper_link_get()/link_set()` dispatch runtime link operations.
- Dependencies/integration: central consumer of nearly every other helper file plus IPD/PIP/PKO/SPI/FPA board and errata helpers.
- Risks: dense model/pass/interface matrix with many hard-coded assumptions; the IPD pointer-alignment erratum fix constructs and loops back synthetic packets, making it especially delicate; runtime behavior depends on many `CVMX_HELPER_*` configuration macros.
- Study notes: this is the best entry point for understanding interface lifecycle and where per-interface helpers plug in.
