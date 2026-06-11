# Research: sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit.h

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit.h`
- Private header for the cxgbit offload driver: defines core device/socket/listener state, skb control-block overlays, command/DDP metadata, and function prototypes shared across the cxgbit implementation files.
- Important symbols/config: `struct cxgbit_device`, `cxgbit_np`, `cxgbit_sock`, `cxgbit_cmd`, `cxgbit_iso_info`; state/flag enums for device and connection lifecycle; `union cxgbit_skb_cb` overlays `skb->cb`; inline refcount helpers and WR queue helpers (`cxgbit_sock_enqueue_wr`, `cxgbit_sock_dequeue_wr`); `cxgbit_cplhandlers[NUM_CPL_CMDS]` is the CPL dispatch table.
- Dependencies/integration: pulls in Linux net/core APIs, target iSCSI headers, and multiple Chelsio private headers (`t4_*`, `cxgb4_*`, `l2t`, `libcxgb_ppm`, `cxgbit_lro.h`); used by the cxgbit object files declared in the local Makefile. Risks/study notes: skb CB overlay usage is fragile and assumes exclusive ownership of `skb->cb`; the WR queue helpers take skb refs (`skb_get`) and rely on matching release paths elsewhere; `cdev2ppm()` dereferences an indirect firmware/PPM pointer, so DDP/offload debugging likely starts here.
