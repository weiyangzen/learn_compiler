# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/response_manager.h

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/response_manager.h`
- Purpose: defines response-list structures, request status/error codes, list identifiers, and the response-manager API.
- Important symbols: `struct octeon_response_list` is a list head + spinlock + pending count; `OCTEON_ORDERED_SC_LIST`, `OCTEON_DONE_SC_LIST`, and `OCTEON_ZOMBIE_SC_LIST` are the soft-command paths actually used by the visible code; `MAX_ORD_REQS_TO_PROCESS` caps per-pass ordered completion work.
- Status model: separates driver-side request states (`OCTEON_REQUEST_PENDING`, `_TIMEOUT`, etc.) from firmware-originated status codes via `FIRMWARE_STATUS_CODE(status)`.
- Dependencies/integration: used by request-manager and NIC control paths to track async request lifecycle and by waiters to interpret completion status.
- Risks: the enum namespace mixes generic request states and special sentinel values like `OCTEON_REQUEST_NO_IQ_SPACE = 0x7FFFFFFF`; callers must not treat statuses as small dense enums.
- Study notes: the comments here explain why ordered processing exists and why per-invocation work is bounded.
