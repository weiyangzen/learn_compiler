# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-board.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-board.c`
- Purpose: board-specific policy layer for port PHY mapping, fallback link detection, interface port-count overrides, and USB clock type.
- Important symbols: `cvmx_helper_board_get_mii_address()` large board-type switch; `__cvmx_helper_board_link_get()` deprecated/non-DT link discovery using simulator defaults or in-band RGMII status; `__cvmx_helper_board_interface_probe()` trims supported ports for certain boards; `__cvmx_helper_board_usb_get_clock_type()` maps board type to clock source.
- Dependencies/integration: driven by `cvmx_sysinfo_get()->board_type`; called by generic helper code for probe/link handling.
- Risks: hard-coded board tables can drift from real hardware; fallback link logic warns that DT should replace it; unsupported board types degrade to `-1` or down links with debug output.
