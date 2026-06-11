# Research: sources/bpf-next/drivers/nfc/st95hf/core.c

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/nfc/st95hf/core.c`
Implements the ST95HF NFC transceiver’s main Linux NFC digital-layer driver over SPI. It owns probe/remove, protocol selection, RF on/off, request submission, IRQ handling, response parsing, and small controller-specific protocol workarounds such as WTX and ATS/FWI handling.

Important symbols/configuration:
- `ST95HF_SUPPORTED_PROT`, `ST95HF_CAPABILITIES` define digital-layer exposure.
- `cmd_array[]` is the controller command template table for echo, protocol select, register writes, field off, and WTX response.
- `struct st95hf_context` holds SPI context, NFC digital device, GPIO/regulator handles, current RF/framing state, callback state, and teardown synchronization.
- `st95hf_send_recv_cmd()` is the generic command serializer/modifier for `cmd_array[]`.
- `st95hf_select_protocol()`, `secondary_configuration_type4a/b()` encode per-tech bring-up.
- `st95hf_in_send_cmd()` wraps outbound NFC frames with ST95HF transport headers and arms async completion via IRQ.
- `st95hf_irq_thread_handler()` is the core async receive path; it handles WTX, error decoding, frame trimming, and completion callback dispatch.

Dependencies/integration:
- Relies on `spi.c` helpers for synchronous/asynchronous SPI exchange.
- Integrates with `net/nfc/digital` through `struct nfc_digital_ops`.
- Uses GPIO `"enable"`, optional regulator `"st95hfvin"`, SPI IRQ, and DT compatible `"st,st95hf"`.

Risks:
- `st95hf_irq_thread_handler()` uses `static bool wtx`; that state is shared across all device instances, not per-device.
- The ISO14443B post-select delay comment says 5-6 ms, but code sleeps 50-60 ms.
- Response handling assumes fixed trailer/error-byte layouts per RF tech; malformed/short frames would be fragile.
- `MAX_RESPONSE_BUFFER_SIZE` is fixed and coupled to SPI receive behavior.

Study notes:
- Follow the command flow: `in_configure_hw()` sets RF/framing, `in_send_cmd()` sends, hard IRQ wakes thread, thread calls `st95hf_spi_recv_response()`, then `st95hf_error_handling()` and `st95hf_response_handler()`.
- WTX support is implemented by reprogramming protocol select timing fields, replying asynchronously, then restoring defaults.
