# Research: sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_boot_abi.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_boot_abi.h`
- Purpose: packed firmware boot ABI for boot parameters, logger config, buttress boot-register layout, and boot-state/error codes.
- Important symbols: `struct ia_gofo_logger_config`, `enum ia_gofo_buttress_reg_id`, `struct ia_gofo_boot_config`, `struct ia_gofo_secondary_boot_config`, `enum ia_gofo_boot_state`, `IA_GOFO_FW_BOOT_STATE_IS_CRITICAL()`.
- Dependencies: common/syscom ABI headers and kernel integer types.
- Integration role: defines the memory layout written by `ipu7-boot.c` and the register protocol used to start/stop ISYS/PSYS firmware.
- Risks: heavily layout-sensitive because of `#pragma pack(push, 1)` and shared host/firmware interpretation; any field-order drift breaks boot.
- Study notes: the register ID enum maps directly to buttress FW boot parameter registers used in runtime code.
