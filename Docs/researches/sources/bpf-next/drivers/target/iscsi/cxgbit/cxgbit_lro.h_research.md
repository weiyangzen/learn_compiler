# Research: sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit_lro.h

Source group: `group-003353-faa14b357d8d`
Grouped report: `Docs/researches/groups/group-003353-faa14b357d8d_research.md`

## `sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit_lro.h`
- Purpose: Shared metadata definitions for `cxgbit` large-receive-offload iSCSI reassembly.
- Important symbols/config: `struct cxgbit_lro_cb` tracks per-aggregated-skb state; `struct cxgbit_lro_pdu_cb` tracks per-PDU header/data/status fragments and digest/DDP status; `PDUCBF_*` encodes receive progress and error state; `LRO_SKB_{MAX,MIN}_HEADROOM` sizes skb headroom for metadata.
- Dependencies: `struct sk_buff`, `MAX_SKB_FRAGS`, and `struct cxgbit_sock` from the transport. The DDP status bit-shift macros match Chelsio CPL status encoding.
- Integration role: This header is the contract between the LRO ingest path in `cxgbit_main.c` and the PDU-processing path in `cxgbit_target.c`. It lets the driver queue aggregated RX skbs while still recovering per-iSCSI-PDU boundaries, lengths, fragments, and digest/DDP results.
- Risks and study notes: The metadata footprint is fixed by `MAX_SKB_FRAGS`; correctness depends on all producers respecting `pdu_idx`, `frags`, and fragment indices. The header is small but ABI-like within the driver because multiple files interpret the same skb headroom layout.
