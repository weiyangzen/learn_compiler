# Research: sources/bpf-next/include/net/nfc/llc.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/nfc/llc.h`
- Purpose: public interface for NFC LLC implementations that sit between HCI and a physical transport.
- Important symbols: `nfc_llc_allocate/free/start/stop`, `nfc_llc_rcv_from_drv`, `nfc_llc_xmit_from_hci`; callback typedefs `rcv_to_hci_t`, `xmit_to_drv_t`, `llc_failure_t`.
- Dependencies: depends directly on `nfc_hci_dev` and `sk_buff`.
- Integration role: abstracts transport-specific framing/flow control so HCI code can use named LLC implementations such as `LLC_NOP_NAME` or `LLC_SHDLC_NAME`.
- Risks/study notes: the header exposes only opaque `struct nfc_llc`; lifecycle ordering between HCI device and LLC instance matters, but implementation details are elsewhere.
