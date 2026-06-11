# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_vout.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_vout.c`
- **Purpose/integration:** Full V4L2 output implementation for MGB4 outputs. It configures serializers, initializes FPGA output registers and default CMT clocks, owns vb2 queue + DMA submission to output frame queues, exposes timing/format ioctls, and blocks userspace open when the output is in hardware loopback mode.
- **Risks/study notes:** Output timings are largely register/sysfs-driven: `vidioc_s_dv_timings()` just returns the current timings and does not apply the caller’s request. Like VIN, teardown does not visibly cancel pending work before free. `fh_open()`’s loopback rejection is central to the design: direct HW IN->OUT mode and userspace output streaming are mutually exclusive.
