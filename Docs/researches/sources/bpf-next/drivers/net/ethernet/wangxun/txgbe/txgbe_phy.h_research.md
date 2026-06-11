# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_phy.h

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_phy.h`
Purpose: tiny public interface for the PHY/phylink support implemented in `txgbe_phy.c`.

Important symbols/configuration:
- Exports `txgbe_link_irq_handler()`, `txgbe_init_phy()`, and `txgbe_remove_phy()`.

Dependencies:
- Relies on `struct txgbe` being visible through including translation units.

Integration role:
- Lets the main driver call PHY init/remove and wire the link interrupt handler without exposing internal helpers.

Risks:
- No forward declaration for `struct txgbe` here; successful inclusion depends on include ordering in users.

Study notes:
- This header is intentionally narrow; the real contract details live in `txgbe_type.h` and `txgbe_phy.c`.
