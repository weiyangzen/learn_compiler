# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sriov.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sriov.c`
Purpose/role: SR-IOV enable/disable orchestration, PF-side VF info initialization, PF2VF response workqueue handling, and persistence of SR-IOV config across restart paths. Important symbols: `adf_schedule_vf2pf_handler()`, `adf_enable_sriov()`, `adf_disable_sriov()`, `adf_sriov_configure()`, `adf_reenable_sriov()`, and the PF workqueue init/exit helpers.
Dependencies/integration: uses PF/VF messaging, device up/down, config store, PCI SR-IOV APIs, and per-VF locks/ratelimits. Risks/study notes: the requested `numvfs` is ignored and hardware-max VFs are enabled, device restarts are part of enable/disable, and interrupt re-enable after VF message handling only happens on successful protocol handling.
