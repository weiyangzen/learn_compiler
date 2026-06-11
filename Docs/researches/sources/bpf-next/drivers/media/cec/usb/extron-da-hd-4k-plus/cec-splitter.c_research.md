# Research: sources/bpf-next/drivers/media/cec/usb/extron-da-hd-4k-plus/cec-splitter.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/usb/extron-da-hd-4k-plus/cec-splitter.c`
- Purpose: generic CEC policy engine for a splitter with one input CEC endpoint and multiple output endpoints. It propagates power/active-source/latency semantics between ports.
- Important symbols: `cec_splitter_unconfigured_output`, `cec_splitter_configured_output`, `cec_splitter_received_input`, `cec_splitter_received_output`, `cec_splitter_nb_transmit_canceled_output`, `cec_splitter_poll`; helper flows aggregate `Give Device Power Status` and `Request Current Latency` replies across outputs.
- Dependencies/integration: depends only on CEC core APIs and `cec-splitter.h` state. Consumed by the Extron transport driver, but intentionally generic.
- Risks: nonblocking request tracking uses `msg.sequence | (1U << 31)` conventions; correct pairing depends on CEC core sequence semantics. Message handling is intentionally selective; many opcodes are dropped or converted into Feature Abort. Shared state updates in poll path rely on callers holding/using adapter locks correctly.
- Study notes: splitter state is defined as “keep outputs consistent with splitter standby state”. On missing/failed replies, power defaults to splitter power state and latency defaults to 1.
