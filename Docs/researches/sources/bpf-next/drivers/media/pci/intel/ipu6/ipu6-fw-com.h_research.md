# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-fw-com.h

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-fw-com.h`
- Purpose: public interface for the firmware communication layer.
- Important symbols: `struct ipu6_fw_syscom_queue_config` and `struct ipu6_fw_com_cfg` define queue counts, token sizes, DMEM offset, FW-specific config blob, and cell callbacks; exported APIs cover prepare/open/ready/close/release plus token accessors.
- Dependencies: forward declarations only; concrete queue/token ABI stays private to the `.c`.
- Integration role: lets higher-level drivers configure syscom without embedding queue allocator details.
- Risks: callers must supply consistent queue counts/sizes and valid cell callbacks, or `ipu6_fw_com_prepare()` will fail/return `NULL`.
- Study notes: `SYSCOM_BUTTRESS_FW_PARAMS_ISYS_OFFSET` shows ISYS uses buttress boot params offset 0.
