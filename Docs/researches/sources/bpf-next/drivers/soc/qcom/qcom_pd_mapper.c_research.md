# Research: sources/bpf-next/drivers/soc/qcom/qcom_pd_mapper.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/qcom_pd_mapper.c`
- Purpose: in-kernel Protection Domain mapper service that answers servreg/QMI queries mapping service names to protection-domain names and instance IDs.
- Important symbols/configuration: `struct qcom_pdm_domain_data` defines static domain/service topology; large `qcom_pdm_domains[]` DT match table selects SoC-specific domain arrays. Global singleton state lives in `__qcom_pdm_data` with refcounting across auxiliary-device users.
- Dependencies: QMI server infrastructure (`qmi_handle_init`, `qmi_add_server`, `qmi_send_response`), QRTR via qmi layer, OF machine matching, and message schemas from `pdr_internal.h`.
- Integration role: publishes the `SERVREG_LOC` server so remote clients can query available domains without a userspace daemon on supported platforms.
- Risks: service/domain database is compiled-in and SoC-specific, so unsupported or incomplete domain lists fall back to `-ENODEV`. `qcom_pdm_add_domain()` can partially populate services before later insertion failure; cleanup relies on global teardown rather than per-domain rollback.
- Study notes: every domain is auto-added to `tms/servreg`, then optionally to extra service names. `SERVREG_LOC_PFR_REQ` is only logged/rate-limited and always acknowledged successfully.
