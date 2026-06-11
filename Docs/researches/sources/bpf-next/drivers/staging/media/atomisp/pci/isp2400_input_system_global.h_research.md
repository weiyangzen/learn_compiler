# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp2400_input_system_global.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp2400_input_system_global.h`
Global type/config definitions for ISP2400 input system. It defines counts/capacities, source/sink/routing/buffering enums, several config structs (`input_system_cfg_t`, `sync_generator_cfg_t`, `tpg_cfg_t`, `prbs_cfg_t`, `csi_cfg_t`), IB buffer description, and config-flag bits. Integration role is platform-wide schema for configuring CSI, FIFO, PRBS, and buffering resources. Risks: comments indicate historical churn (`ALX`, commented typedef), and many fields are untyped `u32` even when they represent enums or constrained values.
