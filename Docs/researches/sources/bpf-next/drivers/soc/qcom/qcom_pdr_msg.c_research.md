# Research: sources/bpf-next/drivers/soc/qcom/qcom_pdr_msg.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/qcom_pdr_msg.c`
- Purpose: QMI element-info tables for Qualcomm protection-domain/servreg messages.
- Important symbols/configuration: exported `servreg_*_ei` arrays describe TLV layout, field sizes, optional flags, string bounds (`SERVREG_NAME_LENGTH`, `SERVREG_PFR_LENGTH`), and nested structs like `servreg_location_entry_ei`.
- Dependencies: generic QMI encoder/decoder layer in `qmi_encdec.c`, structure and constant definitions in `pdr_internal.h`, and `qmi_response_type_v01_ei`.
- Integration role: schema layer shared by PD mapper/server and PDR clients; it is the contract the generic QMI core uses to marshal/unmarshal these messages.
- Risks: these tables are ABI-critical; incorrect `elem_len`, `tlv_type`, or `array_type` breaks wire compatibility. There is no runtime self-validation beyond decode errors.
- Study notes: top-level response/result TLVs consistently reuse `qmi_response_type_v01_ei`; many request/response messages are very small and depend on QMI optional-flag conventions.
