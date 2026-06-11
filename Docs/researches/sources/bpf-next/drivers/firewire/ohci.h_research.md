# Research: sources/bpf-next/drivers/firewire/ohci.h

Source group: `group-001287-e7736d8ae2f3`
Grouped report: `Docs/researches/groups/group-001287-e7736d8ae2f3_research.md`

## `sources/bpf-next/drivers/firewire/ohci.h`
- Purpose: central OHCI register map plus inline helpers for OHCI-specific DMA header formats and self-ID register/buffer decoding.
- Important symbols/config: register offsets/bitfields such as `OHCI1394_HCControl*`, `OHCI1394_LinkControl*`, interrupt event bits, and context base registers; helper families include `ohci1394_at_data_*`, `ohci1394_it_data_*`, `ohci1394_self_id_count_*`, and `ohci1394_self_id_receive_q0_*`.
- Dependencies: Linux integer/endian types; the AT/IT helpers operate on `__le32` arrays while self-ID helpers operate on host-endian `u32`.
- Integration role: shared contract between the driver (`ohci.c`), the early-DMA bootstrap path (`init_ohci1394_dma.c`), and KUnit tests.
- Risks/study notes: the helper APIs expose multiple data layouts that are easy to confuse with actual IEEE1394 wire headers; setters do not validate field width/range, so callers must ensure masked values are already sane.
