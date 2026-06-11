# Research: sources/bpf-next/sound/firewire/dice/dice-interface.h

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-interface.h`
Purpose: protocol/register definition header for the DICE private address space.

Important symbols/configuration: base address `DICE_PRIVATE_SPACE`, section offsets/sizes, global clock/notification/enable/status registers, TX/RX stream registers, and ext-sync definitions. Dependencies/integration: used across transaction/proc/stream code as the authoritative register ABI. Study note: comments are dense and valuable; this file is the primary hardware contract for DICE support.
