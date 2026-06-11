# Research: sources/bpf-next/drivers/peci/internal.h

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/peci/internal.h`
Purpose: private PECI core header defining internal APIs, constants, and the internal `peci_driver`/`peci_device_id` contracts.

Important symbols/configuration: fixed PECI CPU address range `PECI_BASE_ADDR=0x30`, `PECI_DEVICE_NUM_MAX=8`; request allocation/data-access/xfer helper declarations; `struct peci_device_id { const void *data; u32 x86_vfm; }`; `struct peci_driver` with `probe/remove/id_table`; convenience macros `peci_driver_register()` and `module_peci_driver()`.

Dependencies: Linux device/types headers and public PECI types from other headers included by C files.

Integration role: central internal ABI between `core.c`, `device.c`, `request.c`, controller drivers, and PECI function drivers.

Risks: this is not a stable external interface; exported function declarations and structure layout changes would ripple across the whole PECI subsystem.

Study notes: understand this file before reading the rest; it reveals the subsystem layering and the internal-only helpers each compilation unit relies on.
