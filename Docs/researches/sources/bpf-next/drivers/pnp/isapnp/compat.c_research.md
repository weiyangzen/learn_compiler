# Research: sources/bpf-next/drivers/pnp/isapnp/compat.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/isapnp/compat.c`
Purpose: compatibility shim for older ISA PnP APIs. Important symbols: `pnp_convert_id()` translating vendor/function numbers to 7-character IDs and `pnp_find_dev()` searching global or per-card device lists. Dependencies/integration: exported for legacy drivers including `linux/isapnp.h`. Risks/study notes: this file is intentionally adapter code, so it preserves old lookup behavior rather than enforcing newer abstractions.
