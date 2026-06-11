# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf.h

Source group: `group-002509-562b0596b642`
Grouped report: `Docs/researches/groups/group-002509-562b0596b642_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf.h`
- Purpose: primary internal header for the IDPF driver, defining adapter/vport/control structures, feature flags, and many inline helpers.
- Important symbols: core structs `idpf_adapter`, `idpf_vport`, `idpf_vport_config`, `idpf_q_vec_rsrc`, `idpf_rss_data`, `idpf_dev_ops`, and `idpf_reg_ops`. Capability group enum `idpf_cap_field`, reset/vport/user flag enums, and helper macros like `IDPF_CAP_RSS`, `IDPF_CAP_RSC`, and `idpf_for_each_vport`.
- Dependencies: pulls in Linux netdev/PCI/PTP/XDP headers, Intel RDMA IDC headers, `virtchnl2.h`, `idpf_txrx.h`, and `idpf_controlq.h`. Many inline helpers assume fields populated from `virtchnl2_get_capabilities`.
- Integration role: this is the internal ABI for the driver: probe-time adapter state, mailbox/capability state, vport user configuration retained across reset, queue/vector allocation state, and device-specific ops hooks all meet here.
- Risks: very stateful design with many locks (`vport_ctrl_lock`, `vector_lock`, `queue_lock`, `vc_buf_lock`) and persisted user config; reset correctness depends on many fields staying synchronized. `idpf_get_reg_addr()` ends in `BUG()` for unknown offsets, so bad CP-provided MMIO metadata becomes fatal. `idpf_is_queue_model_split()` compiles to “always split” unless singleq support is enabled.
- Study notes: read this file top-down once to understand the driver’s object model. The most important mental split is adapter-global control-plane state versus per-vport datapath/user-config state.
