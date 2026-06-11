# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_vin.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_vin.c`
- **Purpose/integration:** Full V4L2 capture implementation for MGB4 inputs. It configures deserializers, initializes FPGA input registers, requests XDMA user IRQs for frame-ready and signal-change paths, implements vb2 queueing + DMA workers, exposes DV timings/ioctls, and coordinates loopback mode so input queues can keep hardware running for output pass-through.
- **Risks/study notes:** This is the densest MGB4 file. Important study points are loopback helpers (`loopback_active`, `set_loopback_padding`), DMA work from queued hardware addresses, and the separation between detected timings (`get_timings`) and user-overridden timings (`vidioc_s_dv_timings`). Free path does not visibly `cancel_work_sync()` queued work before `kfree`, so teardown races are worth checking carefully.
