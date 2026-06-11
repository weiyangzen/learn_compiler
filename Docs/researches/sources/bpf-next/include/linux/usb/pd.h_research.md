# Research: sources/bpf-next/include/linux/usb/pd.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/pd.h`
- Purpose: central USB Power Delivery protocol definitions, on-wire structs, PDO/RDO constructors/parsers, timing constants, and optional Type-C class registration APIs.
- Important symbols: PD control/data/extended message enums, `PD_HEADER*` and `PD_EXT_HDR*` encoders/decoders, `struct pd_message`, PDO/APDO/RDO construction macros, helper decoders like `pdo_type()`/`rdo_index()`, and PD timing constants.
- Dependencies/integration: depends on Type-C roles/types and bitfield helpers; used by TCPM/TCPCI and any PD-capable controller or subsystem code.
- Risks/study notes: this file mixes spec constants, wire structs, and convenience math; unit conversions are embedded in macros, and one helper appears suspect by inspection: `pdo_epr_avs_apdo_max_voltage_mv()` reads `PDO_EPR_AVS_APDO_MIN_VOLT` rather than `MAX_VOLT`.
