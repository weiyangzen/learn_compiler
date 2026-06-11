# Research: sources/bpf-next/drivers/gpib/gpio/gpib_bitbang.c

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/gpio/gpib_bitbang.c`
- Purpose: Raspberry Pi–oriented software GPIB master using GPIO lines and IRQ-driven handshake sequencing instead of a dedicated GPIB controller chip.
- Important symbols: `struct bb_priv` holds handshake state, EOS config, buffers, IRQ numbers, and listener/talker state; `bb_read()`/`bb_write()` coordinate transfers with `bb_DAV_interrupt()`, `bb_NRFD_interrupt()`, and `bb_NDAC_interrupt()`; `bb_interface` registers the provider.
- Configuration: module params `sn7516x_used`, `pin_map`, and `debug`; pin maps support `"elektronomikon"`, `"gpib4pi-1.1"`, and `"yoga"`; GPIO lookup tables target BCM27xx naming differences.
- Integration role: implements the same `gpib_interface` contract as hardware controllers, so the common core can use it transparently for addressing, reads/writes, EOS, status polling, and controller state changes.
- Limitations visible in comments/code: master-only bias, no real parallel poll support, no return-to-local behavior, no non-master device-mode implementation, and platform assumptions around Raspberry Pi GPIO naming.
- Risks: heavy use of global mutable GPIO descriptor arrays and `gpios_vector`; interrupt mode is changed dynamically via `irq_set_irq_type`, which is timing-sensitive; state is spread across GPIO levels, `board->status`, and `bb_priv` booleans, so recovery from missed/out-of-order IRQs is fragile and mostly logged rather than corrected.
- Study notes: this file is the clearest software-only expression of IEEE-488 handshake behavior in the subset. The comments and phase tracking are useful for understanding the protocol independently of controller silicon.
