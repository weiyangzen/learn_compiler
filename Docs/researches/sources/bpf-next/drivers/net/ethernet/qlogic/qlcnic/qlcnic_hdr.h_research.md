# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_hdr.h

Source group: `group-002626-da71859bf5dc`
Grouped report: `Docs/researches/groups/group-002626-da71859bf5dc_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_hdr.h`
- Purpose: low-level hardware/ABI header defining CRB hub mappings, register windows, device-state constants, bit macros, interrupt register locations, and helper macros used across the qlcnic driver.
- Important symbols/configuration: CRB hub/agent enums, `BIT_0`..`BIT_31`, `QLCNIC_CRB_*` window macros, device state constants (`QLCNIC_DEV_*`, `QLCNIC_DEV_NPAR_*`), opmode constants (`QLCNIC_MGMT_FUNC`, `QLCNIC_PRIV_FUNC`, etc.), address split helpers (`LSW/MSW/LSD/MSD`), pause-control macros, and legacy interrupt layout `QLCNIC_LEGACY_INTR_CONFIG`.
- Dependencies: included by hardware-facing source files and assumes Linux integer types plus `qlcnic_hw.h`; many other files use these values directly in mailbox arguments or MMIO offsets.
- Integration role: acts as the numeric contract between driver code and adapter hardware/firmware. The reset/IDC logic, context mailbox code, and ethtool register dumping all depend on these constants being exact.
- Risks and study notes: this file is macro-dense and easy to misuse because many values are encoded fields rather than plain constants; generated addresses combine hub and agent IDs by convention rather than type safety; duplicated concepts exist for legacy and 83xx-era state/opmode handling, so it is important to track which consumers use which namespace.
