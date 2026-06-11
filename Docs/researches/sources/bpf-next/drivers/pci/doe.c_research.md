# Research: sources/bpf-next/drivers/pci/doe.c

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/doe.c`
- Purpose: generic PCIe DOE mailbox implementation, including mailbox discovery, feature caching, synchronous request/response exchange, workqueue-based serialization, and optional sysfs exposure of discovered features.
- Important symbols: `struct pci_doe_mb` represents one DOE capability instance; `struct pci_doe_task` is the queued request object; `pci_doe()` is the synchronous public API built on `pci_doe_submit_task()` and `doe_statemachine_work()`.
- Protocol flow: `pci_doe_create_mb()` abort-resets the mailbox, caches features via DOE Discovery, and creates an ordered workqueue; each task sends a request, polls for `DATA_OBJECT_READY`, reads/acks dwords, and aborts on timeout or error.
- Dependencies/integration: depends on PCI config-space access to DOE capability registers, xarray storage for features and per-device mailbox list (`pdev->doe_mbs`), workqueues, and sysfs when enabled.
- Risks: any abort failure permanently marks the mailbox dead (`PCI_DOE_FLAG_DEAD`), after which all future submissions fail; busy detection is only polled, so concurrent firmware use is treated as an unrecoverable conflict from Linux’s perspective.
- Study notes: payloads are intentionally treated as opaque bytes, with dword packing/unpacking handled centrally. Feature support lookup is cached rather than rediscovered per request.
