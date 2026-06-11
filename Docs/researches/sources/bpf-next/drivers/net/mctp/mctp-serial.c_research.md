# Research: sources/bpf-next/drivers/net/mctp/mctp-serial.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mctp/mctp-serial.c`
Purpose: MCTP-over-serial implementation using tty line discipline `N_MCTP`, with DSP0253 framing, byte escaping, CRC-CCITT FCS, and a small RX/TX state machine.

Important symbols/config: Fixed `MCTP_SERIAL_MTU` 68, framed MTU `MCTP_SERIAL_FRAME_MTU`, framing bytes `BYTE_FRAME`/`BYTE_ESC`, `enum mctp_serial_state`, and `struct mctp_serial`. TX is scheduled on workqueue via `tx_work`; RX is parsed byte-by-byte in `mctp_serial_push`.

Dependencies/integration: Hooks into tty line discipline ops (`open`, `close`, `receive_buf`, `write_wakeup`) and registers a standard MCTP netdev with `MCTP_PHYS_BINDING_SERIAL`. KUnit tests under `CONFIG_MCTP_SERIAL_TEST` exercise `next_chunk_len()` escaping/chunking behavior.

Risks: TX assumes a single outstanding frame and warns if `txstate != STATE_IDLE`; partial tty writes are handled but state transitions are easy to break. RX does not consume tty flag bytes and treats malformed framing by dropping into `STATE_ERR` until next frame delimiter. Study notes: the KUnit table is the quickest way to understand escaping rules; then inspect `mctp_serial_tx_work` and the header/data/trailer RX helpers.
