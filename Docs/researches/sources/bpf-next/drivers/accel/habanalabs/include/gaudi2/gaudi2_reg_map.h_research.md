# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_reg_map.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_reg_map.h`
- Purpose: semantic aliases for PSOC scratchpad and related control/status registers used in the Gaudi2 driver/firmware handshake.
- Important symbols: aliases such as `mmPID_STATUS_REG`, `mmARM_STATUS_REG`, `mmCPU_RST_STATUS_TO_HOST`, `mmPID_CMD_REQ_REG`, `mmPID_CMD_RSP_REG`, watchdog GPIO registers, and boot-status/error scratchpads.
- Integration role: this header turns generic `mmPSOC_*` and `mmCPU_IF_*` register names into driver-meaningful names for boot flow, interrupt polling, update status, telemetry, and reset-source tracking.
- Dependencies: every alias expands to an MMIO macro defined in other generated register headers; this file is purely a naming layer.
- Notable behavior: the comment on `mmENGINE_ARC_IRQ_CTRL_POLL_REG` documents a lossy design where multiple ARC queue-full events can overwrite each other before firmware handles them.
- Risks/study notes: aliasing hides the physical register block, so debugging often requires resolving back to the underlying `mmPSOC_*` name; scratchpad semantics are protocol-dependent, not self-describing in hardware.
