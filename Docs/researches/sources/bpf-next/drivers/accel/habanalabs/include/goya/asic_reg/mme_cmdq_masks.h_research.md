# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_cmdq_masks.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_cmdq_masks.h`
Bitfield companion for the MME command queue (`MME_CMDQ`) block. It defines `*_SHIFT`/`*_MASK` pairs for global enable/stop/flush/protection/error routing, secure/non-secure ASID+MMBP properties, status/error reporting, completion queue configuration and status, read rate limiting, CP message bases, LDMA offset programming, fence counters/data, CP state, barrier config, and queue buffer debug access.

Dependencies are explicit: this header is meant to be used with the corresponding register-offset header so code can compose values for `mmMME_CMDQ_*` registers safely. Integration role is command-submission/control-plane programming for the MME queue engine, especially CQ/CP/DMA behavior. Risks: many fields are raw-width masks with no value enums, so invalid values are easy to construct; several registers are “reserved” or opaque debug knobs; ASID/MMBP fields imply security-sensitive programming. Study note: the structure mirrors a generic queue-manager design, but this CMDQ variant focuses on CQ and CP-side controls rather than producer-queue push registers.
