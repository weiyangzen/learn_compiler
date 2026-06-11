# Research: sources/bpf-next/drivers/slimbus/qcom-ngd-ctrl.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/slimbus/qcom-ngd-ctrl.c`
- Purpose: Qualcomm SLIMbus NGD controller driver that bridges the generic SLIMbus core to NGD hardware, QMI power/instance selection, DMA-backed message queues, and ADSP SSR/PDR lifecycle events.
- Important symbols: `struct qcom_slim_ngd_ctrl` is the main state carrier; `qcom_slim_qmi_*` handles QMI instance select/power; `qcom_slim_ngd_xfer_msg()` assembles SLIMbus frames and posts TX DMA; `qcom_slim_ngd_rx()` routes replies into `slim_msg_response()`; `qcom_slim_ngd_enable_stream()` emits Qualcomm user messages for stream/channel activation; runtime PM hooks drive `QCOM_SLIM_NGD_CTRL_*` state transitions.
- Dependencies/config: uses Linux SLIMbus core (`slim_controller`, `slim_msg_txn`), DMAengine, QMI/QRTR, Qualcomm SSR notifier + PDR, platform/of bindings, runtime PM, and workqueues. DT compatibles `qcom,slim-ngd-v1.5.0` / `qcom,slim-ngd-v2.1.0` select a register offset layout.
- Integration role: registers a top-level controller driver plus a child NGD platform driver; the controller exposes `get_laddr`, `enable_stream`, and `xfer_msg` callbacks into the SLIMbus framework while the child driver owns PM/QMI service discovery and worker setup.
- Risks: `qcom_slim_qmi_send_power_request()` does not check the first `qmi_txn_init()` return before sending; `qcom_slim_ngd_init_dma()` logs TX init failure but does not immediately unwind RX allocations; `of_qcom_slim_ngd_register()` returns after the first child, so visible code supports only one NGD child.
- Study notes: track three planes together when reading this file: message encoding/reply completion, QMI-powered wake/sleep, and SSR/PDR recovery that tears down DMA/QMI then re-enables the controller asynchronously.
