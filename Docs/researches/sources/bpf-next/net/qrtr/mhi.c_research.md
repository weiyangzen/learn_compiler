# Research: sources/bpf-next/net/qrtr/mhi.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/qrtr/mhi.c`
- Purpose: MHI-backed QRTR transport driver that turns an `mhi_device` channel into a `qrtr_endpoint`.
- Important symbols: `struct qrtr_mhi_dev`, `qcom_mhi_qrtr_send()` for QRTR-to-MHI transmit, `qcom_mhi_qrtr_dl_callback()` for MHI-to-QRTR receive, and `qcom_mhi_qrtr_queue_dl_buffers()` for preposting RX buffers.
- Dependencies: MHI core APIs (`mhi_prepare_for_transfer`, `mhi_queue_buf`, `mhi_queue_skb`), QRTR endpoint register/post helpers, and socket refcount handling for SKB ownership.
- Integration role: one concrete remote-node transport below `af_qrtr.c`; probe/register exposes the channel to the core, and callbacks feed parsed frames upward.
- Risks and study notes: RX buffers are devm-allocated and recycled, so reset/error handling depends on correct `transaction_status` interpretation; PM hooks unprepare/reprepare channels around suspend unless the controller is already in `MHI_STATE_M3`.
