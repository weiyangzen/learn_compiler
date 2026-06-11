# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs-data.h

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs-data.h`
- Public in-memory schema for parsed static-data firmware. It turns compact binary records into normal C structures with pointers, counts, and typed subobjects.
- Key objects: `struct ccs_reg` for arbitrary register payloads; `struct ccs_rule` for conditional read-only/manufacturer/frame-format/PDAF-readout overrides; `struct ccs_pdaf_pix_loc` and related descriptor groups for PDAF geometry; `struct ccs_data_container` as the aggregate root.
- Ownership model matters: nearly every pointer in `ccs_data_container` points into a single `backing` allocation produced by `ccs_data_parse()`. Callers should free `backing`, not individual members.
- Integration role: `ccs_sensor` embeds two containers (`sdata`, `mdata`) for sensor-level and module-level firmware data, and the register-access path consults the parsed read-only arrays before doing live I2C reads.
- This header is the parser/driver contract, not the wire format; conversion from packed firmware bytes happens in `ccs-data.c`.
- Risks/study notes: field name `num_pixel_desc_grups` is misspelled and becomes part of the internal API; consumers must tolerate partially populated containers because blocks are optional.
