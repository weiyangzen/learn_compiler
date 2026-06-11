# Research: sources/bpf-next/drivers/char/ipmi/ipmi_ipmb.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_ipmb.c`
Kernel IPMB transport/backend that registers an IPMI SMI over I2C, optionally instantiates a separate slave client, formats outbound IPMB frames with checksums and sequence numbers, and uses a dedicated kthread to serialize sends and wait for responses. Important knobs are module/DT parameters for `bmcaddr`, `retry_time_ms`, and `max_retries`; key paths are `ipmi_ipmb_slave_cb()`, `ipmi_ipmb_format_for_xmit()`, and `ipmi_ipmb_thread()`. Risks/study notes: only one pending outbound message is supported (`next_msg`/`working_msg` with `BUG_ON`), response matching is intentionally simple, and the transmit path refuses messages whose final I2C payload exceeds 32 bytes.
