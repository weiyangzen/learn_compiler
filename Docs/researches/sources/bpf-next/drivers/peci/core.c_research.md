# Research: sources/bpf-next/drivers/peci/core.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/peci/core.c`
Purpose: PECI bus core for controller registration, bus matching, device probing/removal, and controller lifetime management.

Important symbols/configuration: `peci_controller_alloc()` allocates a controller, requires `ops->xfer`, assigns an ID via `ida_alloc_max(..., U8_MAX, ...)`, initializes `controller->dev`, and `bus_lock`; `devm_peci_controller_add()` sets device name `peci-%d`, enables runtime PM, copies firmware node, registers the device, and schedules `unregister_controller()` cleanup; `peci_controller_scan_devices()` probes the fixed PECI CPU address range.

Dependencies: generic Linux device model, bus infrastructure, IDA, runtime PM, firmware node/property support; internal PECI helpers from `internal.h`.

Integration role: this is the hub between controller drivers and PECI function drivers. It owns `peci_bus_type`, matches `peci_driver.id_table` entries against `peci_device.info.x86_vfm`, and invokes driver `probe/remove`.

Risks: controller scan failures are intentionally ignored in `devm_peci_controller_add()`, so controller registration can succeed with no children and little visibility beyond logs; bus matching assumes a non-NULL `id_table`.

Study notes: the key abstraction boundary is controller-level `.xfer` versus device-level typed drivers; controller registration triggers bus enumeration immediately.
