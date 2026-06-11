# Research: sources/bpf-next/sound/firewire/dice/dice-transaction.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-transaction.c`
Purpose: DICE low-level register I/O, owner/notification registration, rate/clock reads, global enable, and private-space discovery.

Important symbols/configuration: `snd_dice_transaction_{read,write}`, `snd_dice_transaction_get_{clock_source,rate}()`, notification callback, owner compare-swap registration, `get_subaddrs()`, and init/reinit/destroy routines. Dependencies/integration: foundational layer for all DICE control/stream code; uses FireWire transactions and address handlers directly against `dice-interface.h`. Risks/study notes: owner registration and notification callback sequencing are central for reliability; `get_subaddrs()` validates firmware layout/version before anything else can work.
