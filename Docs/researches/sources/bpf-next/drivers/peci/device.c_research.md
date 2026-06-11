# Research: sources/bpf-next/drivers/peci/device.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/peci/device.c`
Purpose: PECI target-device discovery, identification, creation/destruction, and PECI driver registration support.

Important symbols/configuration: `peci_device_create()` validates target address, avoids duplicates, performs a zero-length Ping via `peci_detect()`, allocates a `peci_device`, initializes its bus/device type, populates `device->info` through `peci_device_info_init()`, names it `<controller-id>-<addr>`, and calls `device_add()`. `peci_get_cpu_id()` reads package config `PECI_PCS_PKG_ID / PECI_PKG_ID_CPU_ID`; `peci_get_revision()` fetches DIB and rejects `dib == 0`; `peci_x86_cpu_family/model()` build the x86 VFM used for driver matching.

Dependencies: PECI request helpers, CPU-related constants from `<linux/peci-cpu.h>`, Linux device core, and `peci_bus_type`.

Integration role: bridges raw controller reachability to typed `peci_device` objects that bind against PECI drivers like `peci-cpu`.

Risks: device detection treats `-EIO` and `-ETIMEDOUT` as “not present for now” and suppresses them, which avoids noisy failures but can hide transient/controller issues; delete uses a global mutex plus `device->deleted` flag to avoid double-unregister races.

Study notes: the address space is fixed (`0x30`-`0x37`), and logical socket ID is derived directly as `addr - PECI_BASE_ADDR`.
