# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx-ldb-helper.h

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx-ldb-helper.h`
- Purpose: shared macros, structs, enums, and helper prototypes for i.MX LDB bridge implementations.
- Important symbols/config: control-bit macros, `enum ldb_channel_link_type`, `struct ldb_channel`, `struct ldb`, and helper declarations.
- Dependencies/integration: establishes the data model used by helper code and platform drivers.
- Risks/study notes: `ldb_ctrl` is intentionally shared mutable state across channels; dual-link semantics are encoded in `link_type`, not discovered dynamically after init.
