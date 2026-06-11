# Research: sources/bpf-next/drivers/rpmsg/rpmsg_internal.h

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/rpmsg_internal.h`
- Purpose: internal RPMsg contracts for this directory.
- Important symbols: `struct rpmsg_device_ops` and `struct rpmsg_endpoint_ops` define the backend vtables; `to_rpmsg_device()` / `to_rpmsg_driver()` helpers; inline `rpmsg_ctrldev_register_device()` binds a pseudo-device to `"rpmsg_ctrl"`.
- Dependencies/integration: included by RPMsg core, transports, and in-tree helper drivers.
- Risks: comments mark several ops optional, and core wrappers surface different failure codes for missing ops; backend/client code must not assume feature completeness.
- Study notes: best quick reference for what a backend must supply before reading `virtio_rpmsg_bus.c` or Qualcomm backends.
