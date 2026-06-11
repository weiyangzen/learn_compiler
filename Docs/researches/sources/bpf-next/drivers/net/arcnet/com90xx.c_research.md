# Research: sources/bpf-next/drivers/net/arcnet/com90xx.c

Source group: `group-002352-e3f0a5864e5e`
Grouped report: `Docs/researches/groups/group-002352-e3f0a5864e5e_research.md`

## `sources/bpf-next/drivers/net/arcnet/com90xx.c`
- Purpose: driver for COM90xx ARCnet cards with memory-mapped shared packet RAM, including multi-stage autoprobe across I/O ports and shared-memory windows.
- Important symbols/config: `com90xx_probe()` implements staged discovery: reserve/reset candidate ports, scan shared-memory ranges for `TESTvalue`, verify writable mirrors, correlate ports to memory by reset effects, and call `com90xx_found()`; `com90xx_found()` allocates the netdev, determines mirror extent, reserves memory/IRQ, ioremaps packet RAM, installs hardware callbacks, reads station ID, and registers the device.
- Dependencies/integration: depends on COM9026 register definitions, `ioremap`/`request_mem_region`, IRQ probing, and ARCnet core callbacks; keeps global `cards[]/numcards` for multiple detected devices and exposes boot/module params `io`, `irq`, `shmem`, `device`.
- Risks/study notes: probe logic is intentionally conservative and complex; mirror detection mutates the signature byte and relies on precise shared-memory alias behavior; stage-5 logging uses `*p` while iterating by `index`, which is worth sanity-checking during study because it is easy to misread.
