# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/hbm.c

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/hbm.c`
Purpose: host bus message protocol engine for ISHTP: startup/version handshake, firmware client enumeration/property discovery, connect/disconnect responses, flow-control accounting, DMA transfer/ACK protocol, fixed-client handling, and suspend/resume notifications. Important symbols: `ishtp_hbm_start_req()/wait()`, `ishtp_hbm_dispatch()`, `recv_hbm()`, `ishtp_hbm_cl_*`, DMA handlers, and fixed-client helpers `ishtp_send_suspend()/resume()`.

Dependencies/integration: sits between hardware IPC reads/writes and higher-level client code; drives `ishtp_device` state transitions, allocates FW client tables, queues loader work when `ISHTP_SUPPORT_CAP_LOADER` is advertised, and primes DMA negotiation. Risks/study notes: this file is the protocol state machine; main review targets are state validation during reset, ISR vs workqueue split in `recv_hbm()`, flow-control credit correctness, and DMA address/size validation.
