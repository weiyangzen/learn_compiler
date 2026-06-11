# Research: sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_dbg.c

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_dbg.c`
- Purpose: verbose debug dump helpers for registers, endpoint status, status-report rings, and BD lists.
- Important symbols: `bdc_dbg_regs`, `bdc_dump_epsts`, `bdc_dbg_srr`, `bdc_dbg_bd_list`.
- Dependencies: verbose device logging plus structure/register definitions from `bdc.h`.
- Integration role: called from command, core, and endpoint code when `CONFIG_USB_GADGET_VERBOSE` is enabled.
- Risks: debug-only, but useful for understanding ring state and hardware pointer drift; no locking is enforced here.
- Study notes: `bdc_dbg_bd_list()` is the most informative helper when tracing enqueue/dequeue bugs because it prints both virtual and DMA addresses plus raw BD words.
