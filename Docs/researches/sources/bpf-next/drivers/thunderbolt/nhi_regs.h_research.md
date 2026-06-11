# Research: sources/bpf-next/drivers/thunderbolt/nhi_regs.h

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/nhi_regs.h`
- Purpose: hardware ABI header for NHI BAR/VSEC register layout and ring descriptor format.
- Important symbols/config:
  - `enum ring_flags` encodes DMA ring control bits.
  - `struct ring_desc` is the hardware descriptor ABI.
  - BAR register ranges for TX/RX rings, options, notify/interrupt masks, throttling, vector allocation, caps, reset, mailbox, firmware status.
  - VSEC register offsets for ICL-era firmware ready/UUID/LTR/mailbox/force-power handling.
  - `enum icl_lc_mailbox_cmd` defines LC mailbox commands.
- Dependencies: used extensively by `nhi.c`, `nhi_ops.c`, and older firmware-start paths in `icm.c`.
- Integration role: authoritative binary-tooling contract between driver and host controller hardware/firmware.
- Risks: bitfield-heavy structures/macros assume hardware-defined packing and endian expectations; callers rely on exact layout.
- Study notes: treat this as the ABI map when reverse-reading register accesses in `nhi.c`/`nhi_ops.c`.
