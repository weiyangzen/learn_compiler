# Research: sources/bpf-next/drivers/net/arcnet/com90io.c

Source group: `group-002352-e3f0a5864e5e`
Grouped report: `Docs/researches/groups/group-002352-e3f0a5864e5e_research.md`

## `sources/bpf-next/drivers/net/arcnet/com90io.c`
- Purpose: driver for COM90xx ARCnet cards using I/O-mapped packet memory instead of shared memory.
- Important symbols/config: `com90io_probe()` validates fixed I/O base, resets the card, checks status/signature, optionally auto-probes IRQ, then hands off to `com90io_found()`; `com90io_found()` requests IRQ/I/O region, installs `arcnet_local.hw` callbacks, switches config to I/O-mapped 8-bit mode, reads station ID from card memory, and registers the netdev; module params are `io`, `irq`, `device`.
- Dependencies/integration: uses COM9026 register layout and generic ARCnet helpers for packet I/O and interrupt handling; `com90io_reset()` and buffer copy helpers back the ARCnet core’s transmit/receive path.
- Risks/study notes: there is no real autoprobe for base I/O, only validation of a user-supplied address; mode is switched back out of `IOMAPflag` on module exit for compatibility with the memory-mapped driver; IRQ autoprobe depends on post-reset `NORXflag` behavior and is hardware-timing sensitive.
