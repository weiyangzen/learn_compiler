# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe.h

Source group: `group-002518-4dada6fe5775`
Grouped report: `Docs/researches/groups/group-002518-4dada6fe5775_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe.h`
- Purpose: central `ixgbe` driver header defining adapter/ring structures, feature flags, constants, helper macros, and major function prototypes.
- Important symbols: `struct ixgbe_adapter`, `struct ixgbe_ring`, `struct ixgbe_q_vector`, `enum ixgbe_tx_flags`, `enum ixgbe_state_t`, XDP/PTP/devlink fields, ring-state bit helpers, and feature flags `flags`/`flags2`.
- Configuration role: this header is the main internal ABI across `ixgbe` source files; it encodes queue sizing, descriptor math, build-time feature gates (`CONFIG_*`), and subsystem ownership fields.
- Dependencies: broad Linux networking, PCI, PHY, time/PTP, devlink, XDP, DCB, IPsec, and optionally FCoE/debugfs/hwmon APIs.
- Integration role: unifies classic data path, XDP, SR-IOV, devlink, firmware, and PTP within one adapter object; devlink region pointers and port state added here support the new E610 management code.
- Risks: very high coupling; small structural or flag changes can impact multiple subsystems; compile-time optional members and inline helpers can make behavior config-sensitive.
- Study notes: for this subset, focus on adapter fields referenced by devlink (`devlink`, `devlink_port`, `nvm_region`, firmware flags), PTP fields, and queue/ring layout used by data-path helpers.
