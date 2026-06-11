# Research: sources/bpf-next/drivers/accel/qaic/mhi_controller.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/qaic/mhi_controller.h`
- Purpose: declares QAIC MHI controller lifecycle helpers.
- Important symbols: register/free/start-reset/reset-done APIs.
- Dependencies: opaque `struct mhi_controller`, `struct pci_dev`.
- Integration role: small boundary between QAIC core driver and MHI transport setup.
- Risks: reset APIs assume caller coordinates with broader QAIC device state.
- Study notes: no extra state types are exposed here, keeping MHI internals localized.
