# Research: sources/bpf-next/drivers/crypto/bcm/spum.h

Source group: `group-001224-9d881be293c8`
Grouped report: `Docs/researches/groups/group-001224-9d881be293c8_research.md`

## `sources/bpf-next/drivers/crypto/bcm/spum.h`
- Purpose: SPU-M wire-format header definitions and constants used by `spu.c` to build/parse requests and responses.
- Important symbols/configuration: `struct BDESC_HEADER`, `BD_HEADER`, `MHEADER`, `SCTX`, `SPUHEADER`; flag/mask macros for MH, SCTX cipher/hash configuration, ICV/IV behavior, BD suppression, payload/status sizing, and response header sizes.
- Risks/study notes: structures are explicitly big-endian and bitfield macros are transport-format oriented, so host-order access must always go through `cpu_to_be*`/`be*_to_cpu`; `SPU_HEADER_ALLOC_LEN` is a cross-generation allocation bound and depends on external `MAX_KEY_SIZE`/`MAX_IV_SIZE`.
