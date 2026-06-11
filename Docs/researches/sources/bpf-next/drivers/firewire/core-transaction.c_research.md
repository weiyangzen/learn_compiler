# Research: sources/bpf-next/drivers/firewire/core-transaction.c

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/firewire/core-transaction.c`
- Purpose: implements asynchronous FireWire transaction submission/completion, split-timeout handling, response generation, address-handler dispatch, CSR/topology-map handling, and core module init/cleanup.
- Important symbols: transaction APIs `__fw_send_request()`, `fw_run_transaction()`, `fw_cancel_transaction()`, `fw_cancel_pending_transactions()`, `fw_send_response()`, `fw_get_response_length()`, `fw_request_get_timestamp()`; address APIs `fw_core_add/remove_address_handler()`; request/response handlers `fw_core_handle_request()/response()`.
- Dependencies: uses `struct fw_card_driver` send/cancel/read/write hooks, global `fw_workqueue`, `fw_device_ops`, xarray from `core-device.c`, PHY/async header helpers, and tracepoints.
- Integration role: this is the protocol core for asynchronous request/response handling. It also registers built-in address spaces for topology map, standard CSR registers, and low-memory fallback, and injects default vendor/model descriptors into the config ROM at module init.
- Transaction model: outgoing requests allocate a transaction label, queue a `fw_transaction`, and rely on transport callbacks plus optional split-timeout timers for completion. Incoming requests are materialized as `struct fw_request` with preserved header/data and a precomputed response timestamp.
- Address handling: exclusive address handlers are range-allocated with overlap checks except for FCP, where multiple listeners are allowed and all matching handlers are invoked. Removal uses RCU plus `kref`/completion to wait for in-flight callbacks.
- Risks: heavy concurrency. Many comments explicitly note where `irqsave` could be relaxed only if local-destination requests never run in IRQ context. `handle_registers()` has `BUG()` for CSR regions expected to be hardware-handled, so unsupported controller models must honor that assumption. FCP handler growth uses `krealloc_array(..., GFP_ATOMIC)` and may silently stop adding listeners on allocation failure.
- Study notes: split timeout is programmable via CSR writes handled internally. Module init registers bus, chrdev, built-in address handlers, and two textual descriptors (`Linux Firewire`, `Juju`) contributing to generated config ROMs.
