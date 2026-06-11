# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_irq.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_irq.h`
- Public header for TXGBE interrupt helpers.
- Exposes queue IRQ request, misc IRQ setup/free, and interrupt enable control.
- Integration role: called from `txgbe_main.c` open/close and device bring-up paths.
- Study note: misc IRQ domain management stays private to the TXGBE family.
