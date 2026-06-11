# Research: sources/binutils-gdb/sim/cris/dv-rv.c

Source group: `group-000606-f1ae2e8a2494`
Grouped report: `Docs/researches/groups/group-000606-f1ae2e8a2494_research.md`

## `sources/binutils-gdb/sim/cris/dv-rv.c`
- Purpose: remote virtual device framework that connects the CRIS simulator to an external process over a socket, supporting remote register access, interrupt injection, DMA-style memory traffic, mailbox commands, watchdogs, and an offline dummy mode.
- Important symbols: `enum rv_command` defines protocol commands; `hw_rv_device` stores all mappings and connection state; `hw_rv_send`, `hw_rv_read`, and `hw_rv_handle_incoming` implement packet transport; `hw_rv_read_mem`, `hw_rv_write_mem`, and `hw_rv_irq` handle remote-initiated DMA/IRQ traffic; `hw_rv_reg_read`, `hw_rv_reg_write`, and `hw_rv_mbox` handle local MMIO accesses.
- Configuration: properties include `reg`, `remote-reg`, `mem`, `remote-mem`, `mbox`, `host`, `port`, `dummy`, `intnum`, `intmultiple`, `max-poll-ticks`, `watchdog-interval`, and `mem-burst-mask`. `dummy` replaces the socket with a local register image; `mbox` reserves a 4-byte trigger address for mailbox exchanges.
- Dependencies: heavy use of simulator hardware APIs (`hw_attach_address`, DMA helpers, event queue, port events, property readers), plus POSIX socket/time APIs (`socket`, `connect`, `select`, `read`, `write`, `gettimeofday`, `gethostbyname`).
- Integration role: this is the main co-simulation adapter. It exposes a local MMIO register block, optionally a mailbox trigger, and an interrupt output port, while polling the remote peer using scheduled simulator events with exponential backoff.
- Risks: protocol is rigid and mostly synchronous; unexpected packet types abort. Partial connection failures are deferred by storing `saved_errno` until the first real use. DMA sizes are constrained by `mem_burst_mask` and small fixed stack buffers, with heap fallback only for larger transfers. The poller bootstrap uses a private layout hack (`struct sim_hw { struct hw *tree; }`) to traverse the HW tree.
- Study notes: the highest-value reading order is `hw_rv_finish` for configuration, `hw_rv_reg_read/write` for local-visible behavior, then `hw_rv_handle_incoming` plus `hw_rv_read_mem`/`hw_rv_write_mem`/`hw_rv_irq` for remote-driven behavior. The long protocol comment is effectively part of the implementation contract.
