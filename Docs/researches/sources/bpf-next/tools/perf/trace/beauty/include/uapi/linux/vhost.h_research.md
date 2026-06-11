# Research: sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/vhost.h

Source group: `group-004542-5cd9263853a9`
Grouped report: `Docs/researches/groups/group-004542-5cd9263853a9_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/vhost.h`
- Purpose: userspace ABI for controlling in-kernel vhost virtio accelerators, including feature negotiation, vring setup, worker management, backend binding, and device-family-specific ioctls for net/scsi/vsock/vdpa.
- Important symbols/configuration: base ioctls `VHOST_GET/SET_FEATURES`, owner lifecycle `VHOST_SET_OWNER`/`RESET_OWNER`, memory and logging setup, vring configuration ioctls, worker ioctls `VHOST_NEW_WORKER`/`FREE_WORKER`, backend feature ioctls, and the large `VHOST_VDPA_*` control surface.
- Dependencies: includes `linux/vhost_types.h`, `linux/types.h`, and `linux/ioctl.h`; most ioctl payload structs come from `vhost_types.h`, so this header is the command-number layer over shared ABI types.
- Integration role: this is the control-plane contract hypervisors use to drive vhost devices; in perf trace beautification it is the source of ioctl command names and high-level semantic grouping.
- Risks: ordering/state rules matter heavily here: ownership must be established first, some changes are invalid while active, and worker/vring/device state is cross-coupled. Because many ioctls reuse shared structs with index/num dual-use fields, decoding without command context is error-prone.
- Study notes: read in phases: device ownership and features, memory/logging, vring setup and eventfds, backend-specific extensions, then modern vdpa controls. The comments document lifecycle constraints that are effectively part of the ABI.
