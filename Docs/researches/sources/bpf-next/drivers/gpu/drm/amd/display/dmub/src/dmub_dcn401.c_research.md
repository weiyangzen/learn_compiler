# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`
- Purpose: DCN4.01 backend. It largely mirrors DCN32/35 mailbox and boot flows, but adds a register-based inbox0/outbox0 command path and host interrupt control.
- Important symbols/configuration: `dmub_srv_dcn401_regs` is static/const using fixed segment base `SEG2`; standard reset/backdoor/mailbox/GPINT functions are present. New helpers write/read `DMCUB_REG_INBOX0_MSG0..14`, `DMCUB_REG_INBOX0_RDY/RSP`, `DMCUB_REG_OUTBOX0_MSG0/RSP`, and `HOST_INTERRUPT_CSR`; `static_assert(sizeof(*cmd) == 64)` hard-binds the register-mailbox ABI.
- Dependencies/integration/risk/study notes: selected for `DMUB_ASIC_DCN401` and enables both FB and REG command interfaces. Risks: fixed segment-base assumption, large switch-based payload marshalling that depends on exact 64-byte command packing, and duplicated reset/diagnostic code shared with other generations by copy rather than common helpers.
