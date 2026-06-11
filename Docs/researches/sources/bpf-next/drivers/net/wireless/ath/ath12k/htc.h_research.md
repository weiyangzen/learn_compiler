# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/htc.h

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/htc.h`
- Purpose: HTC wire-format definitions, service/endpoint IDs, endpoint state, and public HTC APIs.
- Important symbols:
  - HTC bitfields/macros for header and message parsing;
  - packet/layout structs: `ath12k_htc_hdr`, `ath12k_htc_ready*`, `ath12k_htc_conn_svc*`, `ath12k_htc_record*`;
  - enums: HTC message IDs, versions, connection status, service groups/IDs, endpoint IDs, RX/TX flags;
  - runtime state: `ath12k_htc_ep_ops`, `ath12k_htc_ep`, `ath12k_htc`.
- Dependencies: Linux skb/list/timer/kernel headers.
- Integration role: protocol contract for `htc.c` and higher-level users that register endpoint callbacks.
- Risks: service IDs and message layouts are firmware ABI; endpoint count and control buffer sizes constrain runtime behavior.
- Study notes: `ATH12K_HTC_SVC_ID_WMI_CONTROL[_MAC1/_MAC2]` are the only services given explicit target TX credits in the shown code.
