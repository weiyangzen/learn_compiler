# Research: sources/bpf-next/net/qrtr/smd.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/qrtr/smd.c`
- Purpose: RPMSG/SMD-backed QRTR transport.
- Important symbols: `struct qrtr_smd_dev`, `qcom_smd_qrtr_callback()` for incoming RPMSG payloads, and `qcom_smd_qrtr_send()` for outgoing QRTR frames.
- Dependencies: RPMSG endpoint APIs, QRTR endpoint helpers, and standard SKB linearization/freeing.
- Integration role: simplest QRTR transport in the subset; it registers one `qrtr_endpoint` per RPMSG device and hands all framing to the QRTR core.
- Risks and study notes: receive side treats malformed packets as logged-but-consumed (`rc = 0`), which avoids backpressure into RPMSG but can mask persistent framing issues.
