# Research: sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_config_abi.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_config_abi.h`
- Purpose: minimal firmware configuration ABI for watchdog settings.
- Important symbols: `IPU_CONFIG_ABI_WDT_TIMER_DISABLED`, `IPU_CONFIG_ABI_CMD_TIMER_DISABLED`, `struct ipu7_wdt_abi`.
- Integration role: embedded into subsystem-specific config blocks such as ISYS and PSYS config structs.
- Risks: small header, but these fields affect firmware hang-detection behavior directly.
- Study notes: in visible code, ISYS init sets both watchdog timers to zero, effectively disabling them.
