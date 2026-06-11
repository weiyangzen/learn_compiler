# Research: sources/bpf-next/drivers/net/ipa/gsi_trans.h

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/gsi_trans.h`
- Purpose: Public transaction API for higher IPA layers and command code.
- Important symbols/configuration: `IPA_COMMAND_TRANS_TRE_MAX`, `struct gsi_trans`, pool APIs, transaction allocation/add/commit helpers, and single-byte read helpers.
- Dependencies/integration: Included by `ipa_cmd.c` and likely endpoint data-path code; paired with `gsi_trans.c` implementation and `gsi.h` channel/runtime definitions.
- Risks: The union in `struct gsi_trans` overlays opaque `data` with `cmd_opcode[]`, so callers must respect command-vs-data transaction usage; `used_count` and `rsvd_count` are small `u8` fields, safe only because channel TLV limits are kept bounded elsewhere.
- Study notes: The API is intentionally low-level: callers build SGL-backed or command-backed transactions, but ownership transfers to the core once committed.
