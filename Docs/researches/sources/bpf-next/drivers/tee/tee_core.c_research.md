# Research: sources/bpf-next/drivers/tee/tee_core.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/tee/tee_core.c`
- Purpose: core TEE subsystem char-device, ioctl marshalling layer, device/context lifetime management, client UUID generation, and the `tee` bus for in-kernel client drivers.
- Important symbols: `teedev_open()/close_context()`, `teedev_ctx_get()/put()`, `tee_session_calc_client_uuid()`, ioctl handlers for `TEE_IOC_*`, `tee_device_alloc()/register()/unregister()`, `tee_client_open_context()` and related client APIs, `tee_bus_type`.
- Dependencies/integration: all concrete TEE drivers plug in through `struct tee_desc` ops; user ABI conversion centers on `struct tee_ioctl_*`, `struct tee_param`, shared-memory ID lookup, and optional supplicant ops; creates `/dev/tee*` and `/dev/teepriv*`.
- Risks/study notes: correctness depends on careful unwind of shared-memory refs and session handles on every ioctl error path; login handling explicitly blocks kernel-only login methods from userspace; the file contains three similar invoke paths (`open_session`, `invoke`, `object_invoke`) with near-duplicate marshalling logic, so ABI changes need synchronized edits.
