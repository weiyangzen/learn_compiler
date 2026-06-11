# Research: sources/bpf-next/drivers/rpmsg/qcom_glink_rpm.c

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/qcom_glink_rpm.c`
- Purpose: Qualcomm GLINK transport backend over RPM message RAM, bridging shared-memory FIFOs plus mailbox/IRQ into `qcom_glink_native`.
- Important symbols: `rpm_toc{,_entry}` describe a 256-byte TOC trailer in message RAM; `glink_rpm_pipe` wraps `qcom_glink_pipe` with MMIO `head/tail/fifo`; `glink_rpm` holds IRQ, mailbox, and the native GLINK instance.
- Core logic: `glink_rpm_{rx,tx}_*` implement ring-buffer accessors; `glink_rpm_tx_write()` enforces 4-byte header alignment and pads messages to 8-byte boundaries; `glink_rpm_parse_toc()` locates RX/TX FIFO descriptors by `RPM_RX_FIFO_ID`/`RPM_TX_FIFO_ID`.
- Dependencies/integration: DT property `qcom,rpm-msg-ram`, IRQ from OF, mailbox framework, and `qcom_glink_native_probe()/remove()/rx()`. Probe wires pipe callbacks, resets local `tx_pipe.head` and `rx_pipe.tail`, then hands both pipes to the native GLINK layer.
- Risks: probe unconditionally zeroes shared head/tail state, so attach semantics assume ownership/reset is safe. TOC parsing tolerates invalid individual entries and only hard-fails if RX/TX descriptors remain missing. No TX-space reserve is applied here, so correctness depends on native GLINK respecting backend capacity.
- Study notes: compare with `qcom_glink_smem.c`; both implement the same `qcom_glink_pipe` contract with different shared-memory discovery/allocation rules.
