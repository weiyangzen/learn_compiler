# Research: sources/bpf-next/drivers/firewire/phy-packet-definitions.h

Source group: `group-001287-e7736d8ae2f3`
Grouped report: `Docs/researches/groups/group-001287-e7736d8ae2f3_research.md`

## `sources/bpf-next/drivers/firewire/phy-packet-definitions.h`
- Purpose: inline helper library for IEEE1394 PHY packet formats, especially `PHY_CONFIG` and `SELF_ID` packets and multi-quadlet self-ID sequences.
- Important symbols/config: `phy_packet_*` accessors for packet identifier/root/gap-count fields; `self_id_sequence_enumerator_next()` for walking grouped self-ID quadlets; `self_id_sequence_get_port_status()`/`set_port_status()` expose packed port-status fields.
- Dependencies: the header only includes `linux/types.h`, but also uses `ERR_PTR`, `ENODATA`, and `EPROTO`, so it relies on include-order context from its includers.
- Integration role: consumed by `ohci.c` for self-ID synthesis/parsing and by `packet-serdes-test.c` for vector validation.
- Risks/study notes: `phy_packet_self_id_extended_set_sequence()` appears wrong: it shifts by `SELF_ID_EXTENDED_SHIFT` instead of `SELF_ID_EXTENDED_SEQUENCE_SHIFT`, so nonzero sequence values would be encoded into the wrong bit positions; current tests only cover sequence `0`, so this bug would not be detected.
