# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_rdma.c

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_rdma.c`
- Purpose: provides the main RDMA control plane for both RoCE and iWARP personalities: resource bitmap management, device/port capability setup, FW start/stop, CQ/QP/SRQ/TID APIs, interrupt plumbing, DPM toggling, and exported `qed_rdma_ops`.
- Important symbols: generic bitmap helpers `qed_rdma_bmap_alloc*()` / `qed_bmap_release_id()` / `qed_rdma_bmap_free()`, lifecycle `qed_rdma_info_alloc()/free()`, core allocation/setup/start/stop path `qed_rdma_alloc()/setup()/start_fw()/stop()`, query helpers, CQ/QP/SRQ/TID operations, and `qed_rdma_ops_pass`.
- Dependencies: broad integration with context/ILT management, SPQ ramrods, LL2, MCP drain, RoCE/iWARP submodules, PCI config capability reads, interrupt tables, and many resource macros (`RESC_*`, `FEAT_NUM`, `QED_ELEM_*`).
- Integration role: central personality-agnostic RDMA façade. It owns shared RDMA resources and dispatches protocol-specific behavior to `qed_roce.*` or `qed_iwarp.*`.
- Risks: many operations rely on strict lock discipline around shared bitmaps; violations elsewhere would be hard to debug. Error handling is generally careful, but some flows allocate bitmap IDs before later ILT/SPQ steps and require multi-stage unwind. `qed_rdma_stop()` always calls `qed_rdma_free()` after ramrod submission, so callers must treat stop as terminal for all cached resource pointers.
- Study notes: the file distinguishes “CID map” allocation from “real CID map” liveness, allowing asynchronous protocol submodules to free paired responder/requester contexts later. Device capabilities are partly static constants and partly derived from firmware/resource sizing, config knobs, and PCI features.
