# Research: sources/bpf-next/include/net/nfc/nci_core.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/nfc/nci_core.h`
- Purpose: runtime/core API for NCI devices, tying transport drivers, the NFC core, HCI-over-NCI support, request/response handling, and SPI/UART transports together.
- Important symbols: `struct nci_ops` is the driver-facing vtable; `struct nci_dev` is the central runtime object with queues, workqueues, request completion state, targets, connection table, capabilities learned from reset/init, and stored activation data; `struct nci_conn_info`, `struct nci_hci_dev`, `struct nci_spi`, `struct nci_uart` cover subcomponents.
- Dependencies: built atop `nci.h`, `nfc.h`, kernel work/timer/completion infrastructure, `spi_device`, `tty_struct`.
- Integration role: transport drivers allocate/register an `nci_dev`, implement send/open/init/setup hooks, and then rely on common helpers for core commands, config, data exchange, NFCEE management, and HCI tunneling.
- Risks/study notes: lots of state machines (`enum nci_state`, flags, timers); config stubs differ by `CONFIG_*`; connection credit accounting and variable payload limits are central correctness points.
