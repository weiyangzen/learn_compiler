# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_cmdq_regs.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_cmdq_regs.h`
Register-offset map for the `MME_CMDQ` block. The file exposes the global config/status region (`GLBL_*`), CQ control/status/rate-limit registers, CP message base and LDMA offset registers, fence/status/debug registers, and CQ buffer debug windows.

It pairs directly with `mme_cmdq_masks.h`: offsets come from this file, field packing from the masks file. Integration role is the address skeleton for MME command queue programming within the driver. Risks: there are no producer-queue registers here, so code must not assume this is a full QMAN map; many adjacent offsets differ only by a few bytes, which is fragile for manual arithmetic. Study note: the base window is `0xD9000`, close to but distinct from the broader `MME_QM` block at `0xD8000`, suggesting separate but related queue/control hardware.
