# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_uclo.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_uclo.c`
- Purpose: firmware object loader/parser for QAT. It understands UOF, SUOF, and MOF container formats, validates compatibility/checksums, maps images and init tables, initializes AE memory/registers, and loads/authenticates firmware.
- Important symbols: `qat_uclo_map_obj()` is the top-level entry that optionally resolves an object from MOF and then chooses SUOF vs UOF based on `fw_auth`; `qat_uclo_parse_uof_obj()` builds in-memory image mappings; `qat_uclo_wr_all_uimage()` dispatches authenticated SUOF loading or raw UOF programming; `qat_uclo_build_auth_desc_*()` constructs FCU authentication descriptors for RSA or dual-sign images.
- Dependencies: `qat_hal.c`, firmware format headers (`icp_qat_uclo.h`), anti-rollback checks, PCI ID-based compatibility logic, DMA-coherent allocations for auth chunks, and many internal object-handle structures.
- Integration role: this is the firmware ingestion layer used after HAL setup. It translates binary firmware/container formats into AE ustore contents, local memory initialization, register initialization, and FCU-authenticated load operations.
- Risks: heavy pointer arithmetic over packed binary formats, many ownership/cleanup paths, and broad use of `-EINVAL`/`-ENOMEM` on parse failures make debugging subtle corruption hard; unsupported UOF features are rejected outright, including imported variables, neighbor register tables, `INIT_EXPR`, shared control store, and reloadable modes.
- Study notes: authenticated and unauthenticated chips follow materially different paths; SUOF loading uses FCU auth/load commands, while UOF loading writes ustore/local memory directly through HAL helpers.
