# Research: sources/bpf-next/drivers/mailbox/mailbox-test.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/mailbox-test.c`
- Purpose: generic mailbox test client exposing debugfs `message` and `signal` files to exercise mailbox TX/RX paths, optionally with MMIO-backed payload buffers.
- Important symbols/config: `mbox_test_device` holds TX/RX channels, optional `tx_mmio`/`rx_mmio`, a receive buffer, waitqueue, async notification state, and debugfs root; max sizes are `MBOX_MAX_SIG_LEN=8` and `MBOX_MAX_MSG_LEN=128`.
- Core flow: writing `signal` caches a sideband trigger buffer; writing `message` copies user data, selects either `signal` or full message as mailbox payload, and calls `mbox_send_message()`; `tx_prepare` pushes the message into `tx_mmio` when present; `rx_callback` copies from `rx_mmio` or API payload into `rx_buffer`, wakes blocking readers, and sends `SIGIO`.
- Dependencies/integration: client channels are acquired by name (`tx`/`rx`) through the mailbox framework; debugfs read path uses waitqueue + `poll` + `fasync`; intended as a validation harness for controller drivers.
- Risks/study notes: `message_write` frees `signal` and `message` immediately after `mbox_send_message()`, so it assumes blocking send semantics or controller/client callbacks that complete before return; if both channels are absent probe returns `-EPROBE_DEFER`; `mbox_test_ioremap()` has a fallback plain `ioremap()` path for `-EBUSY` resources.
