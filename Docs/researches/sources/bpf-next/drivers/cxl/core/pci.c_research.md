# Research: sources/bpf-next/drivers/cxl/core/pci.c

Source group: `group-001253-40bdafa203ae`
Grouped report: `Docs/researches/groups/group-001253-40bdafa203ae_research.md`

## `sources/bpf-next/drivers/cxl/core/pci.c`
- Supplies PCI/CXL transport helpers: downstream port creation support, DVSEC range decoding, media-ready polling, endpoint HDM enable policy, CDAT retrieval over DOE, bandwidth/latency estimation, GPF timeout setup, and reset-detection helpers for endpoint decoders.
- Key routines are `cxl_await_media_ready()`, `cxl_dvsec_rr_decode()`, `cxl_hdm_decode_init()`, `read_cdat_data()`, `cxl_pci_setup_regs()`, and `cxl_gpf_port_setup()`. `devm_cxl_add_dport_by_dev()` is the port-topology entry point.
- Integration is with `hdm.c` for decoder emulation/enable sequencing, PCI DOE for CDAT table fetch, register-location discovery for component mappings, and root-decoder policy checks that gate whether legacy DVSEC ranges are acceptable.
- Risks/study notes: HDM enable policy is conservative by design and may leave a device in DVSEC-emulation mode if live ranges are already active and platform-approved; CDAT parsing must reconstruct entries across DOE responses and restore an overwritten dword, so table ingestion is easy to misread; GPF setup maximizes timeout knobs rather than tuning per-platform.
