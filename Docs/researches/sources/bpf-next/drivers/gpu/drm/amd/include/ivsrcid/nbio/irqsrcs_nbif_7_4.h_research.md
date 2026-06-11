# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h`
- Purpose: NBIF 7.4 interrupt source IDs for bus/interface-side errors, doorbells, RAS, mailbox traffic, and PCIe atomic issues.
- Important symbols/configuration: `CHIP_ERR_INT_EVENT`, `DOORBELL_INTERRUPT`, `RAS_CONTROLLER_INTERRUPT`, `ERREVENT_ATHUB_INTERRUPT`, PF/VF mailbox valid/ack pairs, slot power/DPA events, `ATOMIC_UR_OPCODE`, `ATOMIC_REQESTEREN_LOW`.
- Dependencies/integration: used by NBIO/BIF interrupt handling, especially SR-IOV mailbox flows and bus/RAS error paths.
- Risks: virtualization direction matters: PF->VF and VF->PF valid/ack events are distinct and comments specify on whose behalf the interrupt is sent. There is a typo in `ATOMIC_REQESTEREN_LOW`, so code should preserve macro spelling.
- Study notes: this is a compact, domain-specific map. The mailbox quartet (`0x87..0x8A`) is the most integration-relevant cluster for PF/VF coordination.
