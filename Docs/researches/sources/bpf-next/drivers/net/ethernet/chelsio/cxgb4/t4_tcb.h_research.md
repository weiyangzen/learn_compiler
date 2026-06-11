# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_tcb.h

Source group: `group-002437-272e10c7145f`
Grouped report: `Docs/researches/groups/group-002437-272e10c7145f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_tcb.h`
- Purpose: field map for hardware TCP Control Blocks, used when reading/updating per-connection state in offloaded connections.
- Important symbols/configuration: word/shift/mask/value macros for L2T index, SMAC select, flags, RSS info, TCP state, timestamps, sequence numbers, receive window, request queue start, and selected flag bits such as `TF_DROP_S`, `TF_DIRECT_STEER_S`, `TF_CORE_BYPASS_F`, `TF_NON_OFFLOAD_F`.
- Dependencies: no includes, but it uses `__u64`, so it is not self-contained and assumes prior kernel type definitions.
- Integration role: complements CPL operations like `CPL_GET_TCB` and `CPL_SET_TCB_FIELD`; higher-level offload/TLS/iSCSI code can target exact TCB words and bits using these definitions.
- Risks: exact hardware packing is assumed everywhere; any wrong word/shift updates the wrong on-card state. `TCB_T_FLAGS_*` is defined twice identically, which suggests copy/paste maintenance debt. Lack of self-contained includes makes standalone reuse brittle.
- Study notes: naming is systematic: `_W` is TCB word index, `_S` shift, `_M` mask, `_V(x)` encoder. This header is small but semantically critical because it directly addresses live connection state.
