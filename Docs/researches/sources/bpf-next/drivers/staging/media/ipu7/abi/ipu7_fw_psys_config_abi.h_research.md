# Research: sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_psys_config_abi.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_psys_config_abi.h`
- Purpose: PSYS subsystem configuration block.
- Important symbols: `struct ipu7_psys_config` with debug manifest selection, timeout, compression enable, logger config, watchdog config, and debug bitmask.
- Dependencies: boot/config ABI headers.
- Integration role: parallel to ISYS config, but for PSYS-side firmware boot.
- Risks: not referenced in the visible subset, so consumers and exact field semantics must be verified elsewhere.
- Study notes: this suggests PSYS boot supports compression/debug manifest toggles absent from the visible ISYS config.
