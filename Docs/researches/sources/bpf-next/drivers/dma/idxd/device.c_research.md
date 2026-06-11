# Research: sources/bpf-next/drivers/dma/idxd/device.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idxd/device.c`
Large core for runtime device/WQ control: command submission, enable/disable/reset/drain, config shadowing and writes, EVL allocation, portal mapping, IRQ handle permissions, kernel-WQ resource allocation, and driver-side WQ enable/disable orchestration. Key symbols include `idxd_cmd_exec()`, `idxd_device_enable()/disable()/reset()`, `idxd_device_config()`, `idxd_wq_enable()/disable()/drain()/reset()`, `idxd_drv_enable_wq()/disable_wq()`, and the config writers/loaders for groups/WQs. Integration role is the central state machine shared by the `idxd` device driver, dmaengine binding, and cdev/user binding. Major risks are concurrency and state recovery complexity: device commands serialize with interrupts via `cmd_done`, WQ resets preserve sticky hardware config by rereading registers, and failure paths must unwind portals, IRQ handles, percpu refs, and descriptor pools in the right order.
