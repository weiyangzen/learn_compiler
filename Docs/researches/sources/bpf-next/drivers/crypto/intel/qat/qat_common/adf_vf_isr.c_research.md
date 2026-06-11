# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_vf_isr.c

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_vf_isr.c`
Handles VF-side interrupts: MSI allocation, IRQ request, PF→VF message handling, bundle/ring interrupt bottom halves, and asynchronous VF stop/restart coordination via a workqueue. It depends on transport internals for bank 0 response handling and on PF/VF messaging helpers.

Important symbols are `adf_isr`, `adf_pf2vf_bh_handler`, `adf_pf2vf_handle_pf_restarting`, `adf_vf_isr_resource_alloc/free`, and the global `adf_vf_stop_wq`. Risks/study notes: only bank 0 gets a response tasklet here, so VF transport assumptions are fixed; interrupt masking/unmasking order is critical to avoid rescheduling storms.
