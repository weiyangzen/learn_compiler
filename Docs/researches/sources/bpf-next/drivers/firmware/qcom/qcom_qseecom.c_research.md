# Research: sources/bpf-next/drivers/firmware/qcom/qcom_qseecom.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/qcom/qcom_qseecom.c`
- Purpose: lightweight platform driver that discovers known SEE apps and exposes them as auxiliary devices.
- Important symbols: `struct qseecom_app_desc`, `qseecom_client_register()`, `qseecom_client_release()`, `qcom_qseecom_apps[]`, `qcom_qseecom_probe()`.
- Dependencies/integration: depends on `qcom_scm_qseecom_app_get_id()` to resolve app IDs and on the auxiliary bus for handing off app-specific client logic.
- Behavior: for each supported app name, probe asks TrustZone for an app ID; missing apps are silently skipped (`-ENOENT` becomes success), present apps become `struct qseecom_client` auxiliary devices.
- Risks: the supported-app table is static and tiny here; app discovery and device lifetime are cleanly devm-managed, but any app-specific behavior lives elsewhere.
- Study notes: this file is intentionally thin; most interesting protocol work is in `qcom_scm.c` and `qcom_qseecom_uefisecapp.c`.
