# Research: sources/bpf-next/drivers/media/pci/bt8xx/dst_ca.h

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/dst_ca.h`
- Purpose: CA-related constants and a tiny private wrapper struct for DST CA support.
- Important symbols/config: EN50221 tag constants like `CA_APP_INFO_ENQUIRY`, `CA_INFO`, `CA_PMT`, `CA_PMT_REPLY`; retry count `RETRIES`; `struct dst_ca_private`.
- Dependencies: depends on `struct dst_state` and `struct dvb_device` declarations from sibling headers.
- Integration role: shared symbolic values for `dst_ca.c` and any DST CA-adjacent code.
- Risks: mostly a constants header; the main practical risk is silent divergence if command tag values do not match the DST firmware’s expectations.
- Study notes: useful mainly when decoding the message switches in `dst_ca.c`.
