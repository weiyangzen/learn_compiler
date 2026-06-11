# Research: sources/bpf-next/drivers/remoteproc/qcom_sysmon.c

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_sysmon.c`
- Purpose: Qualcomm sysmon companion driver/subdevice that coordinates subsystem restart/shutdown notifications across remote processors using either rpmsg `"sys_mon"` or SSCTL QMI.
- Important symbols/configuration: `struct qcom_sysmon` combines an `rproc_subdev`, rpmsg endpoint state, QMI handle/service address, completion objects for ack/indication/shutdown/service discovery, and notifier/list membership. `sysmon_prepare/start/stop/unprepare` are subdevice callbacks that broadcast SSR state changes and, on stop, optionally request graceful shutdown. Two transports exist: rpmsg string messages (`"ssr:..."`) and SSCTL QMI requests (`SSCTL_SHUTDOWN_REQ`, `SSCTL_SUBSYS_EVENT_REQ`). Global state is tracked in `sysmon_list` and `sysmon_notifiers`.
- Dependencies: Remoteproc subdevice API, rpmsg, QRTR/QMI, device-tree IRQ lookup for optional `shutdown-ack`, blocking notifier chains.
- Integration role: Added by Qualcomm remoteproc drivers via `qcom_add_sysmon_subdev()`. It lets one subsystem announce power transitions to other online subsystems and gives loaders a way to test whether graceful shutdown was acknowledged (`qcom_sysmon_shutdown_acked()`).
- Risks and study notes: The transport selection is dynamic: SSCTL v2 preferred, otherwise rpmsg if the endpoint exists. There is substantial asynchronous state. The code assumes specific SSCTL service version/instance matching, especially modem version 1 special-casing. Study the completion/timeout behavior when shutdown hangs or when rpmsg/QMI services appear late.
