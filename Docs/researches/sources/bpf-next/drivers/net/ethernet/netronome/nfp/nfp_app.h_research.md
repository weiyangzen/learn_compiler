# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_app.h

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_app.h`
- Purpose: central app abstraction contract. It defines app IDs, the large `struct nfp_app_type` callback table, `struct nfp_app`, and many inline wrappers used across the driver.
- Important symbols/config: callback families cover vNIC/repr lifecycle, control messages, TC/BPF/XDP offload, eswitch/SR-IOV, stats, and representor lookup; helpers like `nfp_app_ctrl_has_meta()`, `nfp_app_ctrl_rx()`, `nfp_app_bpf()`, and `nfp_app_dev_get()` are common integration points.
- Integration/risk notes: this header is the interface boundary between core driver code and per-app implementations. Study notes are the locking helpers (`assert_nfp_app_locked()`, `nfp_app_is_locked()`) and the distinction between control-vNIC messages with metadata vs raw data-vNIC control messages.
