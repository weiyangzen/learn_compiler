# Research: sources/bpf-next/drivers/scsi/bfa/bfa_fcs_fcpim.c

Source group: `group-003183-3d4a9df89213`
Grouped report: `Docs/researches/groups/group-003183-3d4a9df89213_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_fcs_fcpim.c`
- Purpose: FCS-side initiator nexus manager. It performs FC-4 session bring-up with PRLI, interprets PRLI replies, decides whether the remote port is a target or initiator, then creates/drives the HAL `bfa_itnim` object and forwards online/offline/tov/sler callbacks to FCS/rport/driver logic.
- Important symbols/configuration: `itnim_sm_table` maps SM functions to exported `enum bfa_itnim_state`; the main states are offline, PRLI send/wait/retry, HAL-rport-online, HCB-online/offline, online, and initiator-only. Retry timing uses `BFA_FCS_RETRY_TIMEOUT` and `BFA_FCS_RPORT_MAX_RETRIES`.
- Main flow: `bfa_fcs_itnim_create()` allocates the FCS-side object from the driver; `bfa_fcs_itnim_brp_online()` starts HAL bring-up for normal rports; `bfa_fcs_itnim_send_prli()` allocates an FCXP and sends PRLI; `bfa_fcs_itnim_prli_response()` parses accept/reject responses and extracts `retry`, `rec_support`, `task_retry_id`, and `confirm` into the FCS ITNIM.
- HAL integration: once FC-4 negotiation succeeds and the remote is a target, the file creates the HAL nexus with `bfa_itnim_create()` and drives `bfa_itnim_online()`/`bfa_itnim_offline()`. HAL callbacks `bfa_cb_itnim_online/offline/tov/sler()` feed back into FCS state and rport events.
- Dependencies: relies on rport state machine events (`RPSM_EVENT_*`), FC frame builders/parsers (`fc_prli_build`, `fc_prli_rsp_parse`), FCXP allocation/send/discard, and bfad callbacks for ITNIM object lifetime and user-visible events/AENs.
- Risks/study notes: two layered state machines interact here: FCS ITNIM and HAL ITNIM. Correctness depends on asynchronous cancellation of FCXP waits, PRLI retry timing, and not creating HAL ITNIMs for well-known addresses or initiator-only peers. The visible code treats command-not-supported PRLI rejects as a clean offline path rather than a retry path, which is an important interoperability choice.
