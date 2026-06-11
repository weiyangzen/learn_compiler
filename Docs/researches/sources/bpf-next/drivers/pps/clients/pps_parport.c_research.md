# Research: sources/bpf-next/drivers/pps/clients/pps_parport.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/clients/pps_parport.c`
Purpose: PPS source over a parallel-port ACK interrupt, optionally polling for clear-edge timing. Important symbols: module param `clear_wait`, `struct pps_client_pp`, `parport_irq()`, `parport_attach()/detach()`, and the `pps_client_index` IDA. Dependencies/integration: depends on parport registration/claiming, PPS core source registration, and uses local interrupt disabling during clear-edge polling to reduce jitter. Risks/study notes: the clear-edge capture path is intentionally fragile and self-disables after repeated timeouts; detach assumes `port->cad` naming to identify ownership, which the code itself labels ugly.
