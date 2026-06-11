# Research: sources/bpf-next/drivers/usb/host/fhci.h

Source group: `group-003433-5105d09b5672`
Grouped report: `Docs/researches/groups/group-003433-5105d09b5672_research.md`

## `sources/bpf-next/drivers/usb/host/fhci.h`
- Purpose: shared FHCI ABI/header defining controller state, packet/TD/ED data structures, register/bit constants, queue helpers, and exported internal APIs.
- Important symbols/config: hardware constants (`USB_CLOCK`, `FHCI_PRAM_SIZE`), transfer status bits (`USB_TD_*`), controller/register bits (`USB_MODE_*`, `USB_E_*`), key structs (`fhci_hcd`, `fhci_usb`, `ed`, `td`, `packet`, `urb_priv`, `endpoint`, `fhci_time_frame`, `fhci_pram`, `fhci_ep_pram`), port/transfer enums, and queue wrappers `cq_*()`.
- Dependencies: Linux USB core, kfifo, GPIO, QE/immap register definitions, and HCD-private layout (`hcd_to_fhci()`/`fhci_to_hcd()`).
- Integration role: establishes the contract across all FHCI compilation units. It also encodes hardware-facing layout constraints for PRAM and endpoint parameter RAM, which are ABI-relevant to the QE microcode interface.
- Risks/study notes: many behaviors are encoded by bitfields and magic constants rather than comments in code paths, so this header is required reading before auditing scheduler or BD logic. `urb_priv` uses a flexible array sized by enqueue-time TD counting, so mismatches there are high-impact.
