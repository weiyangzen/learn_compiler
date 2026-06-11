# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vmc/irqsrcs_vmc_1_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vmc/irqsrcs_vmc_1_0.h`
Purpose: virtual memory controller interrupt source IDs for VM faults/retries and some context-wide events.

Important symbols: `VMC_1_0__SRCID__VM_FAULT` (`0`), `...VM_RETRY` (`1`), `...VM_CONTEXT0_ALL` (`256`), `...VM_CONTEXT1_ALL` (`257`), plus `UTCL2_1_0__SRCID__FAULT` (`0`) and `...RETRY` (`1`).

Dependencies/integration: bridges interrupt decode for both VMC and UTCL2 fault/retry reporting. VM fault handlers and KFD fault paths depend on these values.

Risks/study notes: raw numeric overlap between VMC and UTCL2 IDs is intentional but means the IP block namespace matters. `VM_CONTEXT*_ALL` jumping to `256+` suggests a different interrupt encoding class from simple fault/retry events.
