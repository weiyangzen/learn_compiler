# Research: sources/bpf-next/include/linux/firmware/qcom/qcom_scm.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/firmware/qcom/qcom_scm.h`
- Purpose: main Qualcomm SCM/secure monitor API surface for boot, PAS image auth, secure memory assignment, crypto/ICE, GPU secure config, QSEE app calls, and QTEE invocation.
- Important symbols/config:
  - Version and permission macros: `QCOM_SCM_VERSION()`, `QCOM_SCM_PERM_*`.
  - Core data types: `struct qcom_scm_pas_context`, `struct qcom_scm_vmperm`, `struct qcom_scm_hdcp_req`.
  - Feature families: PAS (`qcom_scm_pas_*`), secure IO/MMU/video assignment, OCMEM, ICE key APIs, HDCP, LMH, SHM bridge, QSEECOM, QTEE.
  - `#ifdef CONFIG_QCOM_QSEECOM` gates QSEE APIs, with `-EINVAL` stubs otherwise.
- Dependencies: Linux error/types/cpumask plus DT binding constants from `<dt-bindings/firmware/qcom,scm.h>`.
- Integration role: central firmware abstraction used by many Qualcomm drivers; this header is effectively the contract between device drivers and secure-world services.
- Risks: large API breadth means callers must know secure-world ABI details exactly; incorrect PAS memory ranges, VM permissions, or key sizes are high-impact. Stubbed-out configs return runtime errors rather than compile failures.
- Study notes: useful to cluster by subsystem rather than scan linearly; QSEECOM/TZ memory pieces connect directly to `qcom_qseecom.h` and `qcom_tzmem.h`.
