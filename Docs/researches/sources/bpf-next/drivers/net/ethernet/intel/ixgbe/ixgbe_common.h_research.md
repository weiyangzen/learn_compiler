# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_common.h

Source group: `group-002519-392f030aeeff`
Grouped report: `Docs/researches/groups/group-002519-392f030aeeff_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_common.h`
- Purpose: public interface for the generic ixgbe support layer plus low-level MMIO helpers and debug/logging macros.
- Important symbols/configuration: function prototypes for generic init, link, EEPROM, DCB-adjacent buffer control, VMDq/VLAN, anti-spoofing, manageability, thermals, and fiber link helpers; failure sentinels like `IXGBE_FAILED_READ_*`; thermal sensor register constants; MMIO helpers `IXGBE_WRITE_REG`, `IXGBE_READ_REG`, `IXGBE_WRITE_FLUSH`; `ixgbe_removed()` null-MMIO guard.
- Dependencies: includes `ixgbe_type.h` and `ixgbe.h`; relies on Linux I/O accessors like `writel`; logging macros depend on `struct ixgbe_adapter` layout and netdev/dev logging APIs.
- Integration role: establishes the cross-file contract used by shared code, per-MAC code, and the rest of the driver. It also standardizes safe register access so callers do not touch `hw_addr` directly.
- Risks: macros like `hw_dbg` and `ixgbe_hw_to_netdev` assume `hw->back` points at an `ixgbe_adapter`; misuse outside that context would be unsafe. Inline write helpers silently no-op if the device is “removed”, which is protective but can mask logic errors during debugging.
- Study notes: this header is the map for `ixgbe_common.c`; the prototype list shows the expected generic services, while the MMIO/logging block shows the foundation every other source file builds on.
