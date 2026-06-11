# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-fw-com.c

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-fw-com.c`
- Purpose: builds and manages the shared syscom queue infrastructure used for host↔firmware messaging.
- Important symbols: private `struct ipu6_fw_sys_queue` and `struct ipu6_fw_syscom_config` describe the firmware-visible ring layout; `ipu6_fw_com_prepare()` allocates one big DMA buffer containing config, queue descriptors, specific FW config, and queue payload storage; `ipu6_fw_com_open()/close()/ready()/release()` control lifecycle; send/recv token helpers manipulate queue pointers stored in device DMEM/register memory.
- Dependencies: IPU6 DMA allocator, IO register access, size/overflow helpers, and caller-supplied `cell_ready`/`cell_start` hooks.
- Integration role: generic transport layer reused by the ISYS firmware client in this subset and likely PSYS elsewhere.
- Risks: queue correctness depends on shared host/FW understanding of ring layout and pointer registers; close only posts an inactive command and actual teardown waits for firmware quiescence; no locking in token helpers, so higher layers must serialize as needed.
- Study notes: the queue size is `configured_size + 1`, leaving one slot empty to distinguish full vs empty; `BUTTRESS_FW_BOOT_PARAM_REG` is the boot-time handoff channel.
