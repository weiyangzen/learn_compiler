# Research: sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_chip.c

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_chip.c`
- Purpose: Board-family-specific hardware initialization and thin wrappers around firmware mailbox operations.
- Important symbols/configuration: `rnpgbe_get_permanent_mac()`, `rnpgbe_reset_hw()`, `rnpgbe_send_notify()`, and `rnpgbe_init_hw()`; board-specific mailbox base selection in `rnpgbe_init_n500()` and `rnpgbe_init_n210()`.
- Dependencies: Mailbox command layer (`rnpgbe_mbx*`), hardware constants from `rnpgbe_hw.h`, and core ether helpers.
- Integration role: Converts generic board type into register bases and firmware mailbox parameters before the main PCI probe proceeds.
- Risks: `hw->port` is hard-coded to `0`, so multi-port distinctions appear unimplemented here; all real initialization depends on firmware cooperation.
- Study notes: This file is intentionally small; most behavior is delegated to firmware rather than programmed directly.
