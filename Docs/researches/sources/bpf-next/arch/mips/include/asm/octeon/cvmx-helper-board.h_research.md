# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-board.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-board.h`
- Purpose: board-specific extension points for helper code, mainly around PHY topology, link discovery, interface probe overrides, and USB clock source.
- Important symbols: `enum cvmx_helper_board_usb_clock_types`; `cvmx_helper_board_set_phy_link_flags_types_t` encodes autoneg/flow-control policy bits; `CVMX_HELPER_BOARD_MGMT_IPD_PORT` is a fake IPD port for management PHY lookup.
- Dependencies/integration: includes `cvmx-helper.h`; all useful operations are extern declarations (`cvmx_helper_board_get_mii_address`, `__cvmx_helper_board_link_get`, `__cvmx_helper_board_interface_probe`, `__cvmx_helper_board_usb_get_clock_type`) expected from board support code.
- Integration role: bridges generic Octeon interface helpers to concrete board wiring and bootloader-assigned board types.
- Risks/study notes: comments make clear every new board requires updates here; behavior depends on external `cvmx_sysinfo`/board-type logic not shown in this subset.
