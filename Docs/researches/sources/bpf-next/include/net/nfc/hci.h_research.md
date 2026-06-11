# Research: sources/bpf-next/include/net/nfc/hci.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/nfc/hci.h`
- Purpose: HCI-layer API for NFC controllers using the ETSI HCI model, including pipe/gate management and data exchange.
- Important symbols: `struct nfc_hci_ops` is the driver vtable; `struct nfc_hci_dev` carries transport queues, timers, LLC binding, gate/pipe maps, async callback state, firmware/version fields, and quirks. The header also defines HCI constants for gates, pipes, hosts, commands, and events.
- Dependencies: generic NFC core (`nfc.h`), LLC abstraction (`struct nfc_llc`), skbuff queues/work/timer infrastructure.
- Integration role: HCI drivers allocate/register an `nfc_hci_dev`, wire a lower-layer LLC/transport, then use helpers like `nfc_hci_send_cmd`, `nfc_hci_connect_gate`, and receive-path entrypoints such as `nfc_hci_recv_frame`.
- Risks/study notes: pipe IDs and gate arrays are fixed-size ABI-like protocol tables; `xmit` must transmit whole buffers synchronously; async callback bookkeeping in `nfc_hci_dev` implies strict serialization expectations.
