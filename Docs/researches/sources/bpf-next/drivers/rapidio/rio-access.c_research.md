# Research: sources/bpf-next/drivers/rapidio/rio-access.c

Source group: `group-003118-c44f191772e2`
Grouped report: `Docs/researches/groups/group-003118-c44f191772e2_research.md`

## `sources/bpf-next/drivers/rapidio/rio-access.c`
- Purpose: thin exported wrappers for local and remote RapidIO configuration-space reads/writes plus doorbell send.
- Important symbols: macro-generated `__rio_local_read/write_config_{8,16,32}` and `rio_mport_read/write_config_{8,16,32}`, with alignment checks (`RIO_16_BAD`, `RIO_32_BAD`) before delegating to `rio_mport->ops`.
- Dependencies/integration: central glue between generic RapidIO callers and controller-specific `rio_ops` implementations such as Tsi721.
- Risks/study notes: logic is intentionally minimal; correctness depends almost entirely on the underlying `rio_ops` methods, but alignment validation here is a hard API contract.
