# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/input_system.c

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/input_system.c`
Main host-side input-system orchestration: receiver controls, GP-device and input-switch reset/config, input-buffer partitioning, configuration conflict detection, channel setup helpers, and configuration commit. This is the highest-value study file in the set; visible risks include partially supported public modes (several channel-config entrypoints feed modes later rejected), `receiver_set_compression()` writing whole compression registers without read-modify-write, deferred/approximate memory accounting for acquisition buffers, and `configuration_to_registers()` stopping short of actually programming all receiver details.
