# Research: sources/bpf-next/net/nfc/nci/rsp.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/nci/rsp.c`
- Purpose: parser and handler for inbound NCI response packets.
- Important symbols: response handlers for `CORE_RESET`, `CORE_INIT` v1/v2, `CORE_SET_CONFIG`, connection create/close, RF discover/map/select/deactivate, and NFCEE commands; top-level dispatcher `nci_rsp_packet`.
- Dependencies: uses request completion (`nci_req_complete`), connection list management, RF state machine fields, and optional proprietary response dispatch via driver op tables.
- Integration role: closes the synchronous request loop started in `core.c`, updates device capability fields from init/reset responses, and instantiates logical connection metadata from `CORE_CONN_CREATE_RSP`.
- Risks: parsing of `CORE_INIT` depends on controller version and expected layout; `conn_info` uses `devm_kzalloc`/`devm_kfree` tied to the NFC device, so list cleanup must stay consistent; command timer is stopped on any response packet before deeper validation.
- Study notes: response handling and notification handling deliberately split state transitions: some requests complete on response, others complete later on notifications such as interface activation or deactivation.
