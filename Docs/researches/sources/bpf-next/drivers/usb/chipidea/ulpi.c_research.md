# Research: sources/bpf-next/drivers/usb/chipidea/ulpi.c

Source group: `group-003401-9454a23e155f`
Grouped report: `Docs/researches/groups/group-003401-9454a23e155f_research.md`

## `sources/bpf-next/drivers/usb/chipidea/ulpi.c`
Purpose: ULPI viewport access support for ChipIdea controllers using an external ULPI PHY.

Important symbols/configuration:
- Viewport bit macros: `ULPI_WAKEUP`, `ULPI_RUN`, `ULPI_WRITE`, `ULPI_SYNC_STATE`, `ULPI_ADDR`, `ULPI_DATA`.
- Access helpers: `ci_ulpi_wait`, `ci_ulpi_read`, `ci_ulpi_write`.
- Lifecycle: `ci_ulpi_init`, `ci_ulpi_exit`, `ci_ulpi_resume`.

Dependencies/integration:
- Depends on ChipIdea register helpers (`hw_read`, `hw_write`, `hw_phymode_configure`) and the kernel ULPI framework (`ulpi_register_interface`).
- Only activates when `ci->platdata->phy_mode == USBPHY_INTERFACE_MODE_ULPI`.

Risks:
- Polling loops are fixed-time busy waits; failures surface as `-ETIMEDOUT`.
- `ci_ulpi_resume()` assumes ULPI sync becomes visible within 100 ms.

Study notes:
- This file is narrow in scope: it exposes a register-backed ULPI bus shim so higher layers can identify/configure the PHY.
- `hw_phymode_configure()` before interface registration is important; otherwise viewport accesses may not work.
