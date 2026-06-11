# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_core.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_core.c`
- Purpose: manages VPU core devices: firmware/rpc memory setup, boot/restore/shutdown, instance allocation, PM/runtime suspend-resume, and core registration under the parent VPU device.
- Important symbols/config: firmware loaders (`vpu_core_load_firmware`, `vpu_core_boot`, `vpu_core_restore`), DMA helpers, instance registration (`vpu_inst_register`/`unregister`), DT parsing of reserved memory, and static core resource descriptors `imx8q_enc`/`imx8q_dec`.
- Dependencies/integration: glues platform resources, mailbox setup, RPC iface init, media child instances, debugfs, PM runtime, and child `amphion-vpu-core` platform devices.
- Risks/study notes: reserved-memory layout is strict (`fw`, `rpc`, `log`, `act` carved from DT regions); hang recovery happens during instance unregister when no instances remain; core selection is load-based but can revive powered-off cores on demand.
