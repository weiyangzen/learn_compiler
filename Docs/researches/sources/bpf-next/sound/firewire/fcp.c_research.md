# Research: sources/bpf-next/sound/firewire/fcp.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fcp.c`
- Purpose: Generic Function Control Protocol / AV/C helper layer for FireWire audio drivers, including synchronous request/response matching and a few common AV/C commands.
- Important symbols/configuration: `avc_general_set_sig_fmt()`, `avc_general_get_sig_fmt()`, and `avc_general_get_plug_info()` build 8-byte AV/C frames. `fcp_avc_transaction()` retries up to `ERROR_RETRIES` with `FCP_TIMEOUT_MS` 125 ms and supports deferred/interim responses via `STATE_DEFERRED`.
- Dependencies/integration: Uses shared `snd_fw_transaction()` to send FCP command writes to `CSR_FCP_COMMAND`; receives responses through a global FireWire address handler registered at module init. Depends on `amdtp_rate_table[]` from the AMDTP layer for SFC/rate conversion.
- Risks: The transaction list is global across all units, so response matching correctness depends on generation/node ID plus selected command bytes. Deferred responses are polled with repeated timeout windows, not an explicit protocol completion deadline.
- Study notes: `response_match_bytes` is the key design choice: callers prefill bytes in the response buffer that must match the returning frame.
