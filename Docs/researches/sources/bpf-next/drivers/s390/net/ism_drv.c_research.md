# Research: sources/bpf-next/drivers/s390/net/ism_drv.c

Source group: `group-003161-8ed149032bf6`
Grouped report: `Docs/researches/groups/group-003161-8ed149032bf6_research.md`

## `sources/bpf-next/drivers/s390/net/ism_drv.c`
- Purpose: implements the s390 ISM PCI driver, integrating hardware commands from `ism.h` with the DIBS subsystem and Linux PCI/IRQ infrastructure.
- Important symbols: `ism_cmd()` serializes device commands with `cmd_lock`; `register_sba()/register_ieq()` and matching unregister helpers allocate/register the summary bit array and event queue; `ism_register_dmb()/ism_unregister_dmb()` allocate DMA buffers, register them with hardware, and map them to DIBS clients; `ism_signal_ieq()` sends remote events; `ism_move()` performs DMB data transfer in page-bounded chunks; `ism_handle_irq()` processes buffer bits and event queue entries; `ism_probe()/ism_remove()` manage lifecycle.
- Dependencies: uses `ism.h` command ABI, DIBS core APIs (`dibs_dev_alloc`, `dibs_dev_add`, client callbacks), PCI DMA/IRQ APIs, s390 zPCI accessors, and debug infrastructure.
- Integration role: this is an adapter driver from ISM hardware into the generic DIBS abstraction. Clients see a `dibs_dev` with operations from `ism_ops`, while the driver hides the command protocol, DMA buffer registration, and IRQ decoding.
- Risks: command transport assumes request/response buffers are reused in place and reads only the fixed header before conditionally fetching the full response; DMB allocation/free uses bitmap bookkeeping plus DMA mappings and must stay synchronized with DIBS client arrays; IRQ handler holds `dibs->lock` while dispatching client callbacks, so callback behavior must be compatible with that context.
- Study notes: the most informative call chain is `ism_probe()` -> `ism_dev_init()` -> `register_sba()/register_ieq()`, then `ism_handle_irq()` for steady-state behavior; `ism_ops` summarizes the driver’s externally visible surface.
