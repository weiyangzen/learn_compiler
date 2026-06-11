# Research: sources/bpf-next/drivers/fpga/dfl-afu-error.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-afu-error.c`
- Purpose: DFL AFU port error-management feature exposing sysfs error state and IRQ-related ioctls.
- Important symbols: port error registers (`PORT_ERROR`, `PORT_FIRST_ERROR`, malformed request registers); `afu_port_err_clear()` masks errors, halts the port via `__afu_port_disable()`, clears matching error bits, then reenables the port.
- Dependencies/integration: feature is conditionally visible through `port_err_group` only when `PORT_FEATURE_ID_ERROR` is enumerated; feature ops provide `.init`, `.uinit`, and `.ioctl`.
- Risks/study notes: clear operation is strict and returns `-EINVAL` if user-supplied value does not match the live error register; if the device is in AP6 low-power state, clears are blocked.
