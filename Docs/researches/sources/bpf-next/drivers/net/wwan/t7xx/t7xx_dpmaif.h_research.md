# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_dpmaif.h

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_dpmaif.h`
- Purpose: public DPMAIF hardware-facing definitions: queue counts, timeout constants, queue state structs, init parameters, interrupt enums, and exported hardware helper prototypes.
- Important symbols/configuration: `struct dpmaif_hw_info`, `struct dpmaif_hw_params`, `enum dpmaif_hw_intr_type`, RX queue IDs `DPF_RX_QNO0/1`, and hardware sizing constants like `DPMAIF_HW_BAT_PKTBUF`, `DPMAIF_HW_MTU_SIZE`.
- Dependencies/integration: shared between low-level DPMAIF register code and higher-level HIF TX/RX control code.
- Risks/study notes: interrupt enum values and array sizing in `struct dpmaif_hw_intr_st_para` define the contract for ISR decoding; queue-count constants drive ring allocation sizes elsewhere.
