# Research: sources/bpf-next/drivers/char/applicom.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/applicom.c`
- Purpose: char driver for Applicom industrial communication boards over PCI and ISA, exposing a misc device `ac` with raw mailbox read/write/ioctl access.
- Important symbols: per-board array `apbs[]`; probe/register helpers `ac_register_board()`, `applicom_init()`; I/O paths `ac_write()`, `ac_read()`, `do_ac_read()`; IRQ handler `ac_interrupt()`; control path `ac_ioctl()`.
- Dependencies: PCI class scan and PCI IDs, optional ISA `mem`/`irq` module params, MMIO byte access only, wait queues for send/receive, and layout definitions from `applicom.h`.
- Integration role: talks almost directly to board shared memory and interrupt registers; user ABI is the raw `struct st_ram_io` plus `struct mailbox` payload contract.
- Risks: byte-at-a-time MMIO is required and easy to break with refactors; global arrays and counts cap support at eight boards; error accounting is inconsistent; visible bug: `ac_read()` computes `ret = do_ac_read(...)` but returns `tmp` (the ready flag, typically `2`) instead of the byte count, which would break normal read semantics.
- Study notes: treat this as a hardware mailbox protocol driver, not a stream device; `ac_ioctl()` commands are board-specific maintenance/debug operations with minimal abstraction.
