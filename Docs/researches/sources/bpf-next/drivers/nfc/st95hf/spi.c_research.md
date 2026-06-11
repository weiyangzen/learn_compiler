# Research: sources/bpf-next/drivers/nfc/st95hf/spi.c

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/nfc/st95hf/spi.c`
Provides the low-level SPI transport for ST95HF: command send, generic response receive, and special echo-response receive.

Important symbols/configuration:
- `st95hf_spi_send()` serializes a transmit transfer, optionally waits for IRQ-backed completion for `SYNC` requests, and protects SPI with `spi_lock`.
- `st95hf_spi_recv_response()` performs a two-stage read: first fetches the response header/length, then reads the remaining payload.
- `st95hf_spi_recv_echo_res()` is a 1-byte receive path for the echo command.

Dependencies/integration:
- Uses `struct st95hf_spi_context` from `spi.h`.
- Completion of sync sends depends on `core.c` IRQ handler calling `complete(&done)`.

Risks:
- No explicit receive-buffer size validation here; callers must provision enough space for decoded length.
- Length decoding depends on ST95HF header bits `0x60` for long frames, so parser correctness is hardware-protocol-critical.
- Sync send timeout is hardcoded to 1 second.

Study notes:
- Locking is split: `st95hf_spi_send()` waits with `spi_lock` held until IRQ completion, while receive helpers also take `spi_lock`; this is safe because sync completion only signals readiness, not data readout.
