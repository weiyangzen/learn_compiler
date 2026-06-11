# Research: sources/bpf-next/drivers/net/ethernet/engleder/tsnep_hw.h

Source group: `group-002447-753649c4d895`
Grouped report: `Docs/researches/groups/group-002447-753649c4d895_research.md`

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_hw.h`
- Purpose: hardware register, descriptor, and bitfield definitions for the TSNEP/EtherCAT MAC block.
- Important symbols/configuration: MMIO offsets for global control/status (`ECM_*`), queue windows (`TSNEP_QUEUE(n)`), gate control (`TSNEP_GC*`, `TSNEP_GCL_*`), RX assignment/filtering, and descriptor formats `struct tsnep_tx_desc`, `tsnep_tx_desc_wb`, `tsnep_rx_desc`, `tsnep_rx_desc_wb`, `tsnep_rx_inline`. Also defines size/layout constants such as `TSNEP_MAC_SIZE`, `TSNEP_QUEUE_SIZE`, `TSNEP_DESC_SIZE`, `TSNEP_DESC_OFFSET`, and `TSNEP_MAX_FRAME_SIZE`.
- Dependencies: pure hardware ABI header used by the rest of the TSNEP driver; only depends on Linux integer types.
- Integration role: canonical source of register offsets and descriptor bit semantics. All MMIO access, queue programming, gate control list programming, and RX/TX descriptor ownership logic elsewhere should trace back here.
- Risks: this file is easy to misuse because many fields are mask/shift pairs with similar names. `TSNEP_DESC_SIZE` and `TSNEP_DESC_OFFSET` are defined twice with identical values, which is harmless here but a maintenance smell. `TSNEP_QUEUE(n)` uses a GNU statement-expression macro, so portability is intentionally kernel/GCC-style only.
- Study notes: treat this as the ABI layer. When debugging queue bugs, map software fields in `tsnep.h` to these descriptor definitions first, then check register programming order against the offsets and owner-counter flags here.
