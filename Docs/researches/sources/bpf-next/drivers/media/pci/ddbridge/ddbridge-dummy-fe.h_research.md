# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-dummy-fe.h

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-dummy-fe.h`
- Purpose: public declaration for the dummy frontend attach helper.
- Important symbols: `ddbridge_dummy_fe_qam_attach()`.
- Dependencies/integration: included by `ddbridge-core.c`; pulls both legacy `linux/dvb/frontend.h` and media `dvb_frontend.h`.
- Risks/study notes: header is intentionally tiny; the only ABI here is the attach function returning a heap-backed `struct dvb_frontend *`.
