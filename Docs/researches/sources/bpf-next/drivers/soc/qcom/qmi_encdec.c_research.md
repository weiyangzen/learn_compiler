# Research: sources/bpf-next/drivers/soc/qcom/qmi_encdec.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/qmi_encdec.c`
- Purpose: generic QMI TLV encoder/decoder plus common response schema export.
- Important symbols/configuration: recursive core functions `qmi_encode()`/`qmi_decode()` operate on `struct qmi_elem_info`; helper paths cover basic integer types, structs, strings, optional flags, and variable-length arrays. `QMI_COMMON_TLV_TYPE` response schema is exported as `qmi_response_type_v01_ei`.
- Dependencies: QMI header/type definitions from `<linux/soc/qcom/qmi.h>`, slab allocation, little-endian conversions, and callers supplying correct element-info arrays.
- Integration role: foundational marshaling library used by the QMI transport/interface and all Qualcomm QMI clients/servers in this subtree.
- Risks: pointer arithmetic is pervasive and assumes correct descriptors; malformed descriptors can cause decode failures or silent misencoding. String rules differ at top-level vs nested level, which is easy to misuse when defining schemas.
- Study notes: top-level elements are TLV-wrapped; nested struct fields are not. Optional fields are represented by adjacent `QMI_OPT_FLAG` entries and skipped with `skip_to_next_elem()`.
