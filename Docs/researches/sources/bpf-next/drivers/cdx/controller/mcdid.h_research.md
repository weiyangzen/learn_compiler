# Research: sources/bpf-next/drivers/cdx/controller/mcdid.h

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/controller/mcdid.h`
- Purpose: internal MCDI helper header: light wrappers, debug macros, buffer sizing, and field accessor macros.
- Important symbols: `MCDI_BUF_LEN`, `cdx_mcdi_if()`, async/quiescence declarations, `MCDI_BYTE/WORD/QWORD`, `MCDI_SET_QWORD`, and debug warning macros controlled by `DEBUG`.
- Dependencies: mutex/kref/rpmsg plus protocol definitions in `mc_cdx_pcol.h`.
- Integration role: bridges generic bitfield helpers from `linux/cdx/bitfield.h` to CDX MCDI request/response structures.
- Risks: macro-heavy accessors depend on exact field metadata names; misuse can silently produce bad marshaling.
- Study notes: this file plus `linux/cdx/mcdi.h` likely defines most of the opaque MCDI struct layout referenced by `mcdi.c`.
