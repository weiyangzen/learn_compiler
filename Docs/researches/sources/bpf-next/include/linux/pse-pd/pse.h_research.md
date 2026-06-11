# Research: sources/bpf-next/include/linux/pse-pd/pse.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pse-pd/pse.h`
Purpose: full public API and model for Power Sourcing Equipment controllers, including PoDL and IEEE 802.3 Clause 33 concepts. Important symbols include controller/state structs (`pse_controller_dev`, `pse_controller_ops`, `pse_pi`, `ethtool_pse_control_status`), interrupt mapping via `struct pse_irq_desc`, budget strategies, and ethtool/control registration APIs with `CONFIG_PSE_CONTROLLER` fallbacks. Integration ties device tree, regulators, ethtool netlink/UAPI enums, PHY/netdev paths, IRQ-driven notifications, and work/FIFO handling; risks are large state surface, driver-owned memory for range arrays, and controller/core split responsibilities around budgeting and notification semantics.
