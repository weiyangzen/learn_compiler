# Research: sources/bpf-next/tools/testing/selftests/pcie_bwctrl/set_pcie_cooling_state.sh

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pcie_bwctrl/set_pcie_cooling_state.sh`
Purpose: discovers a PCIe thermal cooling device and dispatches link-speed/state validation to `set_pcie_speed.sh`. Important symbols/configuration: `PCIEPORTTYPE="PCIe_Port_Link_Speed"`, `ksft_skip=4`, `prerequisite()`, `find_pcie_port()`, `find_sysfs_pci_dev()`, and `-d` argument support to target a specific BDF. Dependencies/integration: requires root, mounted sysfs, thermal cooling devices, and PCI device `current_link_speed` files; uses `mount`, `grep`, `awk`, and direct sysfs parsing. Risks/study notes: matching is string-based on cooling device `type`, and the heuristic picks the port with the largest `(max_state - cur_state)` gap rather than a stable deterministic port ID.
