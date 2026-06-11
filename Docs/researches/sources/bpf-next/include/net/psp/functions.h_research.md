# Research: sources/bpf-next/include/net/psp/functions.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/psp/functions.h`
- Purpose: driver-facing and kernel-facing helper API for PSP device management, encapsulation/receive, association lifetime, and socket/skbuff policy helpers.
- Important symbols: `psp_dev_create`, `psp_dev_unregister`, `psp_dev_encapsulate`, `psp_dev_rcv`, `psp_assoc_put`; under `CONFIG_INET_PSP`, helpers for per-socket association lookup, skb decrypted marking, skb coalescing compatibility, receive policy enforcement, and overhead computation.
- Dependencies: skbuff, RCU, UDP/TCP headers, socket core, PSP types.
- Integration role: glues PSP device drivers to normal socket/TCP paths, especially around decrypted skb tracking and per-flow association policy.
- Risks/study notes: receive policy checks rely on skb extensions (`SKB_EXT_PSP`) and RCU-protected per-socket associations; many helpers collapse to empty stubs when PSP is disabled, so callers must not rely on side effects in all builds.
