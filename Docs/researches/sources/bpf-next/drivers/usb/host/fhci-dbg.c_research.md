# Research: sources/bpf-next/drivers/usb/host/fhci-dbg.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/fhci-dbg.c`
- Purpose/key symbols: Debugfs support for the separate Freescale QUICC Engine FHCI host controller, not EHCI; it tracks IRQ cause statistics in `fhci_dbg_isr()` and exposes register state plus IRQ counters through `regs` and `irq_stat` seqfiles. `fhci_dfs_create()/destroy()` manage the debugfs directory under `usb_debug_root`.
- Dependencies/integration/risks: Depends on `fhci.h`, QE USB register layout, debugfs/seq_file helpers, and HCD-to-device naming. Risk is low and scoped to observability, but register dumps assume the controller/register block remains accessible and meaningful at read time.
