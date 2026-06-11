# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/wsm.h

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/wsm.h`
Purpose: protocol header for CW1200 WSM, defining command IDs, status codes, bitfields, packed message structs, inline MIB helpers, and TX/RX buffer/control APIs.

Important symbols/configuration: protocol constants cover rates, scan modes, PM, queue IDs, HT flags, RX/TX status bits, MIB IDs, events, and request/response IDs; `struct wsm_tx` and `struct wsm_rx` define firmware packet metadata; `struct wsm_cmd` and `struct wsm_buf` are the runtime command/buffer primitives; many inline helpers (`wsm_set_rx_filter`, `wsm_set_tx_rate_retry_policy`, `wsm_set_template_frame`, etc.) reduce common MIB writes to typed calls.

Dependencies: Linux packed integer types, spinlocks, sk_buff, and `struct cw1200_common`.

Integration role: this is the contract between CW1200 driver code and firmware transport, plus the internal API surface used by `wsm.c` and datapath/control modules.

Risks: packed layouts and bit assignments are ABI-critical; several helpers compute payload sizes dynamically, so callers must fill `num`/length fields correctly; numerous undocumented or firmware-specific fields are exposed without strong validation.

Study notes: treat this as the WSM protocol map. The most useful anchors are `struct wsm_tx`, `struct wsm_tx_confirm`, `struct wsm_rx`, MIB IDs, and the queue/link-ID encoding macros.
