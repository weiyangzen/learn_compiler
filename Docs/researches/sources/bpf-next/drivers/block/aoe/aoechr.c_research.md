# Research: sources/bpf-next/drivers/block/aoe/aoechr.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/block/aoe/aoechr.c`
Purpose: AoE control-plane character devices for errors, discovery, interface selection, revalidation, and flush.

Important symbols/configuration: minors `err`, `discover`, `interfaces`, `revalidate`, `flush`; `/dev/etherd/*` naming via `aoe_class`; error ring buffer `emsgs` and `aoechr_error`; file ops `aoechr_{read,write,open,rel}`.

Dependencies/integration: write handlers call into `aoecmd_cfg`, `set_aoe_iflist`, `aoedev_flush`, and a revalidation path that resets device state and sends ATA identify requests. Init registers char major `AOE_MAJOR` and creates device nodes.

Risks: error backlog is fixed-size and silently drops when full; readers block on a single completion and use manual counters; `revalidate` parses a small user buffer and retries identify until sleep is interrupted or an skb is obtained.

Study notes: most user control happens by writing strings to these character devices rather than ioctl-heavy interfaces.
