# Research: sources/bpf-next/include/linux/firmware/qcom/qcom_qseecom.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/firmware/qcom/qcom_qseecom.h`
- Purpose: public header for Qualcomm SEE/QSEECOM client devices. It exposes the client wrapper type and a convenience send helper for talking to a loaded secure app.
- Important symbols: `struct qseecom_client` embeds `struct auxiliary_device` plus `app_id`; `qcom_qseecom_app_send()` forwards to `qcom_scm_qseecom_app_send(client->app_id, ...)`.
- Dependencies/config: includes `auxiliary_bus.h`, DMA types, and `qcom_scm.h`; request/response buffers are documented as TrustZone/TZ memory.
- Integration role: sits above SCM transport, giving auxiliary child drivers an app-scoped API instead of raw SCM app IDs.
- Risks: helper does no validation of `client`, sizes, or memory provenance; misuse of non-TZ DMA buffers will fail in lower layers or violate secure-world expectations.
- Study notes: this file is API-thin; real behavior lives in SCM/QSEECOM implementation and the auxiliary-device registration path.
