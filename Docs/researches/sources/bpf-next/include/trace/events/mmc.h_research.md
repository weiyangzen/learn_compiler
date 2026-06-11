# Research: sources/bpf-next/include/trace/events/mmc.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/mmc.h`
- Purpose: traces MMC request start and completion, including command/stop/sbc metadata and host retune state.
- Important symbols: `mmc_request_start` and `mmc_request_done`; they snapshot nested `mrq->cmd/stop/sbc/data` fields and host retune control bits.
- Dependencies/integration: depends on `struct mmc_host`, `mmc_request`, and command/data substructures; device name comes from `mmc_hostname(host)`.
- Risk/study note: requests are logged structurally but not as per-response timing breakdowns; correlating retries/errors across phases requires matching the request pointer.
