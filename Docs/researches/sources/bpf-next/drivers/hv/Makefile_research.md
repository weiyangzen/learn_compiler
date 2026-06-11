# Research: sources/bpf-next/drivers/hv/Makefile

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hv/Makefile`
- Purpose: object composition for Hyper-V subsystems.
- Important configuration: `hv_vmbus-y` includes `channel.o`; `hv_utils`, `hv_balloon`, `mshv_root`, and `mshv_vtl` are separate modules/objects; `hv_common.o` is always built when `CONFIG_HYPERV=y/m` rules select it.
- Integration role: shows that `channel.c` is part of the VMBus core object, alongside connection management and ring buffer code.
- Study notes: conditional additions (`hv_debugfs.o`, `mshv_debugfs.o`, `mshv_trace.o`) clarify where optional observability hooks live.
