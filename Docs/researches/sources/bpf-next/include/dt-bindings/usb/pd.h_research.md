# Research: sources/bpf-next/include/dt-bindings/usb/pd.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/usb/pd.h`
Comprehensive USB Power Delivery binding/encoding header. It defines PDO/APDO types, bit positions, constructor macros (`PDO_FIXED`, `PDO_BATT`, `PDO_VAR`, `PDO_PPS_APDO`, `PDO_SPR_AVS_SNK_APDO`), fast-role-swap values, and extensive VDO constructors for identity/cable/AMA/VPD metadata; this is effectively protocol encoding infrastructure shared by DT and drivers. Risks are substantial: units vary per field (50mV, 10mA, 250mW, 100mV, etc.), many macros encode raw spec bitfields, and malformed inputs can silently truncate through masks.
