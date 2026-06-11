# Research: sources/bpf-next/drivers/remoteproc/qcom_q6v5_pas.c

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_q6v5_pas.c`
- Purpose: Generic Qualcomm PAS-backed remoteproc driver for many ADSP/CDSP/MPSS/SLPI/WPSS/GPDSP targets that are authenticated and started via SCM PAS services rather than direct register sequences.
- Important symbols/configuration: `struct qcom_pas_data` is the main descriptor table: firmware names, PAS IDs, optional DTB PAS IDs, minidump ID, proxy PD names, load-state/sysmon identifiers, decrypt-shutdown handling, SMEM host busting, and optional memory-region reassignment policy. `struct qcom_pas` stores firmware handles, carveout mappings, region-assignment bookkeeping, subdevices, and PAS contexts. `qcom_pas_start()` performs `qcom_q6v5_prepare()`, proxy power/clocks/regulators, optional DTB auth-reset, main MDT PAS load, carveout map, PAS auth-reset, then waits for start. `qcom_pas_parse_firmware()` combines normal dump-segment registration with SCM-provided resource-table retrieval when IOMMU/hypervisor mediation is present.
- Dependencies: Qualcomm SCM PAS context APIs, MDT PAS loader, IOMMU mapping, PM domains/runtime PM, regulators, minidump helper, GLINK/SMD/PDM/SSR/sysmon subdevices, SMEM lock-busting API.
- Integration role: Broad Qualcomm PAS platform driver selected by a very large `of_match` table. It is effectively the generic secure-loader path for newer platforms.
- Risks and study notes: The driver retains firmware pointers across `load()` into `start()`, so lifecycle assumptions matter. Region reassignment via `qcom_scm_assign_mem()` is descriptor-driven and only partially reversed when `region_assign_shared` is false. DTB firmware is a second authenticated image path on some platforms. Shutdown has a special polling path for encrypted/decrypting subsystems (`decrypt_shutdown`).
