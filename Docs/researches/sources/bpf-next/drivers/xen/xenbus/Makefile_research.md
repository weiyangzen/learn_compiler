# Research: sources/bpf-next/drivers/xen/xenbus/Makefile

Source group: `group-003521-bce6b9e597f6`
Grouped report: `Docs/researches/groups/group-003521-bce6b9e597f6_research.md`

## `sources/bpf-next/drivers/xen/xenbus/Makefile`
- Purpose: build composition for Xenbus support objects.
- Important configuration: always builds `xenbus.o` from `xenbus_client.o`, `xenbus_comms.o`, `xenbus_xs.o`, `xenbus_probe.o`; conditionally adds `xenbus_probe_backend.o` with `CONFIG_XEN_BACKEND`; builds `xenbus_dev_frontend.o` always, `xenbus_dev_backend.o` for backend support, and `xenbus_probe_frontend.o` for frontend bus support.
- Dependencies: Kbuild config symbols `CONFIG_XEN_BACKEND` and `CONFIG_XEN_XENBUS_FRONTEND`.
- Integration role: shows that client/comms/probe pieces are core Xenbus plumbing, while backend/frontend probe/device interfaces are feature-gated.
- Risks: feature availability is split across multiple config symbols; code analysis should not assume backend/frontend probe objects are always linked.
- Study notes: useful as the map of which files are foundational versus optional bus roles.
