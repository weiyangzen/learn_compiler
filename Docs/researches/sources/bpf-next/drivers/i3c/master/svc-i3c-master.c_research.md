# Research: sources/bpf-next/drivers/i3c/master/svc-i3c-master.c

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/svc-i3c-master.c`
- Purpose: standalone Silvaco/Nuvoton dual-role I3C master driver with runtime PM, IBI, Hot-Join, SDR and limited DDR support.
- Important symbols/config: full register map, hardware quirks (`SVC_I3C_QUIRK_FIFO_EMPTY`, `SVC_I3C_QUIRK_FALSE_SLVSTART`, `SVC_I3C_QUIRK_DAA_CORRUPT`), master private structs `svc_i3c_master`, `svc_i3c_xfer`, `svc_i3c_cmd`.
- Core logic: `svc_i3c_master_bus_init()` derives MCONFIG timing fields from the fast clock and bus mode, sets master dynamic address, and records `mctrl_config`. Transfer execution is serialized through `svc_i3c_master_enqueue_xfer()` and `svc_i3c_master_start_xfer_locked()`, which call `svc_i3c_master_xfer()` per command and use polling plus explicit STOP/FORCE_EXIT sequencing.
- Integration: supports CCCs, DAA, I3C/I2C transfers, IBI pools, Hot-Join, and runtime PM; attach/detach paths manage slot/address tables. IBI handling is unusually rich, including manual ACK/NACK, payload capture, Hot-Join workqueue, and hardware IBI auto-rule programming.
- Risks/study notes: arbitration/IBI interactions are a central theme. Many comments describe hardware corner cases and the driver compensates with retries, repeated starts, polling, and FIFO prefilling. The DAA routine intentionally ignores registration failures for later devices to avoid address duplication on future Hot-Join/DAA cycles.
- Build/PM relevance: OF match data selects quirk sets; runtime suspend saves `MCONFIG` and `MDYNADDR`, disables clocks, and restores them on resume.
