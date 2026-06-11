# Research: sources/bpf-next/drivers/input/touchscreen/cyttsp_core.h

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/cyttsp_core.h`
- Purpose: shared ABI/header for the TTSP Gen3 core plus bus frontends.
- Important symbols: wire-format structs `cyttsp_tch`, `cyttsp_xydata`, `cyttsp_sysinfo_data`, `cyttsp_bootloader_data`; transport interface `struct cyttsp_bus_ops`; runtime state `struct cyttsp`; exported `cyttsp_probe()` and `cyttsp_pm_ops`.
- Configuration/dependencies: defines `CY_NUM_RETRY`, state enum `CY_IDLE_STATE/CY_ACTIVE_STATE/CY_BL_STATE`, and embeds flexible `xfer_buf[]` for transport-specific scratch space.
- Integration role: establishes the contract between core logic and I2C/SPI wrappers, especially the register-level `read`/`write` callbacks and shared PM symbol.
- Risks/study notes: packed protocol structs encode endianness assumptions directly; header exposes many internal fields, so core/frontends are tightly coupled rather than opaque.
