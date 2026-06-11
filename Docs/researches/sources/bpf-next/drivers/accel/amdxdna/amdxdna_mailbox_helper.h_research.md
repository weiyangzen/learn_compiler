# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox_helper.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox_helper.h`
- Purpose: helper definitions for synchronous mailbox RPCs.
- Key symbols/config: `TX_TIMEOUT`, `RX_TIMEOUT`, `xdna_notify`, and `DECLARE_XDNA_MSG_COMMON()` macro that constructs request/response/completion scaffolding.
- Dependencies/integration: sits between typed message structs in firmware RPC code and generic mailbox transport.
- Risks/study notes: macro assumes request/response type naming conventions and that response `status` is the first meaningful status field.
