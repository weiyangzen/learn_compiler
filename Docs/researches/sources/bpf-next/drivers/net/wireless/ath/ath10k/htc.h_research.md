# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/htc.h

Source group: `group-002722-375ff7a9ab1b`
Grouped report: `Docs/researches/groups/group-002722-375ff7a9ab1b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htc.h`

Purpose: protocol and host-side definitions for HTC. It declares on-wire headers/messages/trailers, service and endpoint identifiers, endpoint/HTC state structures, and the public HTC API used by the rest of the driver.

Important symbols/configuration:
- On-wire protocol: `struct ath10k_htc_hdr`, `struct ath10k_htc_msg`, `struct ath10k_htc_record`, record/message enums, and connection/status flags.
- Endpoint/service taxonomy: `enum ath10k_htc_svc_id`, `enum ath10k_htc_ep_id`.
- Host-side state: `struct ath10k_htc_ep`, `struct ath10k_htc`, callback tables `struct ath10k_htc_ops` / `struct ath10k_htc_ep_ops`.
- Bundling knobs: `HTC_HOST_MAX_MSG_PER_RX_BUNDLE`, `ATH10K_MAX_MSG_PER_HTC_TX_BUNDLE`, `ATH10K_MIN_CREDIT_PER_HTC_TX_BUNDLE`.
- `ath10k_htc_get_bundle_count()` extracts bundle count from header flags, including extra bits when `max_msgs > 16`.

Dependencies:
- Uses Linux packed/aligned/SKB/completion/bitfield infrastructure.
- Forward-declares `struct ath10k`; implementation in `htc.c` fills behavior.

Integration role:
- Defines the ABI between host ath10k code and firmware HTC messages.
- Provides the shape of callback-driven service connections that HTT and control logic bind to.

Risks:
- This header is protocol-sensitive: packed layout, alignment, and bit definitions must match firmware exactly.
- Naming has some duplicated prefixes (`ath10k_ath10k_htc_*`) that make the API harder to read but do not change semantics.
- Default assumptions about 4-byte alignment and fixed max lengths are embedded in macros and structs.

Study notes:
- Distinguish endpoint ids (transport channels) from service ids (logical protocols).
- `ATH10K_HTC_EP_0` is the control endpoint; data services are dynamically assigned other endpoints during connection.
