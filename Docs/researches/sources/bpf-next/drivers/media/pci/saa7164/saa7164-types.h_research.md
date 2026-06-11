# Research: sources/bpf-next/drivers/media/pci/saa7164/saa7164-types.h

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-types.h`
- Purpose: packed structure definitions for descriptors, command envelopes, DMA metadata, encoder/VBI control payloads, and firmware info exchanged with hardware/firmware.
- Important symbols/configuration:
  - Hardware-facing descriptors: `tmComResHWDescr`, `tmComResInterfaceDescr`, `tmComResBusDescr`, `tmComResDMATermDescrHeader`, format descriptors for TS/PS/VBI.
  - Command path types: `tmComResInfo`, `enum tmComResCmd`, `struct cmd`.
  - DMA/buffer structs: `tmBuffer`, `tmHWStreamParameters`, `tmStreamParameters`.
  - Encoder control payloads: bitrate, aspect ratio, GOP, audio defaults, tuner standards.
- Dependencies:
  - Included by `saa7164.h`; consumed by probe, API, bus, and stream setup code.
- Integration role:
  - Encodes the driver/firmware binary interface; several structures are copied directly from MMIO or sent over the command ring.
- Risks:
  - `tmComResInterfaceDescr` is intentionally not `packed`; comment admits manual padding was used because layout matching was uncertain.
  - Any compiler/layout drift would break descriptor parsing silently.
- Study notes:
  - Map each struct to where it is filled or consumed: descriptor structs in `saa7164-core.c`, stream parameter structs in DVB/encoder/VBI registration, control payloads in API code.
