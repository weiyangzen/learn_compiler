# Research: sources/bpf-next/include/dt-bindings/firmware/qcom,scm.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/firmware/qcom,scm.h`
Purpose: Qualcomm SCM VMID constants for memory ownership/protection assignments. Important symbols are `QCOM_SCM_VMID_*` values for TZ, HLOS, ADSP, CDSP, WLAN, camera/display content-protection regions, TVM, OEMVM, and shared contexts. Dependencies/integration: DT or firmware-facing drivers use these IDs when requesting secure memory assignments via SCM. Risks/study notes: these values carry security-domain meaning; wrong VMIDs can cause access failures or unintended exposure of protected memory.
