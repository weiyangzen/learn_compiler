# Research: sources/bpf-next/drivers/fsi/cf-fsi-fw.h

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/cf-fsi-fw.h`
- Purpose: ABI-style layout header for the ColdFire coprocessor firmware image and its shared SRAM command/status area.
- Important symbols: firmware header offsets (`HDR_*`), firmware/API version fields, GPIO config slots, command/status register encoding (`CMD_STAT_REG`, `CMD_*`, `STAT_*`), command/response data offsets, arbitration register, and optional trace-buffer opcodes.
- Dependencies/integration: consumed by `fsi-master-ast-cf.c` to patch firmware config, drive copro commands, parse responses, and arbitrate GPIO ownership.
- Risks: this is effectively a firmware/kernel shared ABI; offset or semantic drift would break the driver badly. Big-endian layout matters throughout.
- Study notes: understanding this file is key to following `fsi-master-ast-cf.c`; many “magic” SRAM accesses there are named here.
