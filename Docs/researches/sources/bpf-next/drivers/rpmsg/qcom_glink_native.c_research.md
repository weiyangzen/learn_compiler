# Research: sources/bpf-next/drivers/rpmsg/qcom_glink_native.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/rpmsg/qcom_glink_native.c`
- Purpose: main Qualcomm GLINK transport implementation for RPMsg, handling wire protocol negotiation, channel lifecycle, RX intents, fragmentation, flow control, and RPMsg device/endpoint bridging.
- Key symbols: `qcom_glink` transport state with RX/TX pipes and channel IDRs; `glink_channel` tracks local/remote channel IDs, RPMsg endpoint, intent trees, completions, and per-channel work; protocol handlers cover `VERSION`, `OPEN/CLOSE`, `INTENT`, `TX_DATA`, `READ_NOTIF`, and `SIGNALS`.
- Dependencies/integration: transport-agnostic FIFO abstraction comes from `struct qcom_glink_pipe`; file exports `qcom_glink_native_probe/remove/rx()` for concrete frontends, integrates with RPMsg core, ctrl device creation, DT child matching, sysfs attribute groups, and local tracepoints.
- Risks/study notes: this is highly stateful concurrency-heavy code. Important areas are IDR lifetime/refcount symmetry, intent allocation/reuse, blocking TX wakeups via `READ_NOTIF`, and remote/local open-close races. Intentless mode is a distinct execution path that bypasses advertised receive intents and uses a synthetic buffer. Several waits use fixed timeouts; teardown explicitly aborts TX and pending intent requests.
