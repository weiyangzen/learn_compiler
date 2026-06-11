# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-mdm9615.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-mdm9615.h`
Purpose: MDM9615 GCC binding with extensive fabric, GSBI, USB, SATA, modem-subsystem, CE, RPM, and PLL clocks. Integration: acts as the global numeric ABI for a mixed application/modem platform. Risk/study note: very old Qualcomm layout with many fabric/internal clocks and little grouping; studying prefix families (`MSS_`, `GSBI`, `USB_`, `SFAB/AFAB/DFAB`) is the only practical way to navigate it.
