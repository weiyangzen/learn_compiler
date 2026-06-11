# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/device_access/device_access.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/device_access/device_access.h`
Public low-level SRAM/register access contract for the ISP subsystem. Key symbols are `sys_address`/`hrt_address`, global base-address setters/getters, and typed aligned `ia_css_device_load/store_*` entry points plus bulk `load/store`; it depends on `type_support.h` and `system_local.h` for integer/address types. Integration-wise, implementations must add the subsystem base offset transparently; study risk is that alignment, address width, and 64-bit behavior are delegated to unseen implementations.
