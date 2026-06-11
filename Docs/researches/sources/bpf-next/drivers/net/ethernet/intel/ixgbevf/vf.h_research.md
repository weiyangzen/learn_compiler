# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/vf.h

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/vf.h`
Purpose: core VF hardware abstraction types and register-access helpers shared by `ixgbevf`.

Important symbols/configuration: `struct ixgbe_mac_operations`, `struct ixgbe_mbx_operations`, `struct ixgbe_hw`, `struct ixgbe_mac_info`, `struct ixgbe_mbx_info`, `struct ixgbevf_hw_stats`, `struct ixgbevf_info`, and `IXGBE_READ_REG` / `IXGBE_WRITE_REG` wrappers with removed-device protection.

Dependencies: includes PCI/netdevice headers plus `defines.h`, `regs.h`, `mbx.h`.

Integration role: central contract between the high-level driver (`ixgbevf_main.c`) and hardware/mailbox implementations (`vf.c`, `mbx.c`). It also defines the minimal hardware model stored in `adapter->hw`.

Risks: very ABI-heavy. Removed-device detection is just `!(hw_addr)`, so callers rely on disciplined `hw_addr = NULL` teardown. Function-pointer tables make behavior easy to swap, but also easy to mismatch if initialization is incomplete.

Study notes: treat this as the map for the whole VF subdriver; almost every meaningful cross-file dependency is declared here.
