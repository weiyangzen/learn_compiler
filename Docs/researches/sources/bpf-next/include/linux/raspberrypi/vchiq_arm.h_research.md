# Research: sources/bpf-next/include/linux/raspberrypi/vchiq_arm.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/raspberrypi/vchiq_arm.h`
ARM-side runtime bookkeeping for VCHIQ instances, user services, bulk waiters, and top-level driver management. Key structs are `vchiq_drv_mgmt`, `user_service`, and `vchiq_instance`, with optional chrdev registration behind `CONFIG_VCHIQ_CDEV`; the main risks are synchronization complexity across multiple completion queues/semaphores and tight coupling to `vchiq_core.h`.
