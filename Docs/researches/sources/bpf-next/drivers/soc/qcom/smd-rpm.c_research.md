# Research: sources/bpf-next/drivers/soc/qcom/smd-rpm.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/smd-rpm.c`
- Purpose: RPMsg/SMD-backed RPM request driver that sends resource requests to legacy RPM firmware and waits for acknowledgements/errors.
- Important symbols/configuration: on-wire structs are `qcom_rpm_header`, `qcom_rpm_request`, `qcom_rpm_message`; public API is `qcom_rpm_smd_write()`. Requests are capped to `<256` bytes total.
- Dependencies: RPMsg endpoint send/callback path, platform child population, and exported header `<linux/soc/qcom/smd-rpm.h>`.
- Integration role: transport bridge for older RPM-based Qualcomm systems, allowing child drivers to perform RPM resource writes through this endpoint.
- Risks: global static `msg_id` is not atomic but protected by the per-device mutex only if all callers share a device instance; callback parses concatenated RPM message records and assumes aligned lengths are sane. Error mapping is minimal (`resource does not exist` vs generic `-EINVAL`).
- Study notes: callback completes a single shared completion object, so requests are serialized by `rpm->lock`. The probe creates children below the RPMsg device’s OF node.
