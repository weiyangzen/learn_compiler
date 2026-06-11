# Research: sources/bpf-next/drivers/platform/surface/surface_acpi_notify.c

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/surface_acpi_notify.c`
Implements the SAN (`MSHW0091`) ACPI notify bridge that translates ACPI GSBus RawProcess requests into synchronous SSAM requests, relays SSAM battery/thermal events back into ACPI `_DSM` notifications, and exposes a blocking notifier chain for dGPU-related `RQSG` messages. Key protocol pieces are the SAN GSB buffer layouts, `SAN_DSM_UUID`, request CVs (`RQST`, `ETWL`, `RQSG`), delayed battery-event work on `san_wq`, and the public helpers `san_client_link()` / `san_dgpu_notifier_register()`. Integration ties ACPI AML, SSAM controller APIs, and notifier consumers together; the most obvious risk is `san_set_rqsg_interface_device(NULL)` never clearing the stored device because the setter only accepts a non-NULL initial assignment, leaving stale global state on remove.
