# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc.h

Source group: `group-002750-4ed49cbbe3e3`
Grouped report: `Docs/researches/groups/group-002750-4ed49cbbe3e3_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc.h`
- Purpose: shared HTC protocol header. It defines on-wire frame/message formats, service/endpoint IDs, packet metadata, callback interfaces, credit distribution structures, endpoint runtime state, and the HTC backend ops table.
- Important symbols/configuration: HTC header flags, message IDs (`READY`, `CONN_SVC`, `SETUP_COMPLETE`), service IDs for WMI control/data ACs, endpoint IDs, bundling limits, credit distribution reasons, packet flags, control buffer counts.
- ABI/protocol-relevant structs: packed on-wire headers/messages (`htc_frame_hdr`, `htc_ready_msg`, `htc_conn_service_msg`, `htc_conn_service_resp`, trailer record structs); runtime packet container `htc_packet`; callback/connection structs; `htc_endpoint`, `htc_target`, credit/state structs.
- Dependencies: only `common.h` directly, but this file is consumed by core/HIF/debug/HTC backends.
- Integration role: central contract between ath6kl core and both HTC implementations. It binds WMI service channels to endpoint scheduling, TX/RX completion APIs, and credit/accounting behavior.
- Risks: packed/aligned wire structs are highly sensitive to layout changes; buffer pointer conventions in `htc_packet` differ between TX and RX and are easy to misuse; queue depth helper is O(n) and appears in hot paths.
- Study notes: start with `htc_frame_hdr`, `htc_packet`, `htc_endpoint`, and `htc_target`. Those four explain most of the data/control flow in `htc_mbox.c` and `htc_pipe.c`.
