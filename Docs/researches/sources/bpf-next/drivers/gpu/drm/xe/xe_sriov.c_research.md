# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov.c`
- Purpose: top-level SR-IOV mode detection and common init.
- Important symbols: `xe_sriov_mode_to_string()`, `xe_sriov_probe_early()`, `xe_sriov_init()`, `xe_sriov_print_info()`, `xe_sriov_init_late()`, plus MMIO-based `test_is_vf()`.
- Dependencies/integration: bridges PCI SR-IOV capability, PF/VF submodules, and per-device workqueue creation.
- Risks: early probe order matters because PF/VF mode affects later initialization. Non-supported hardware with PCI-advertised VFs gets force-clamped to zero VFs to avoid misconfiguration.
