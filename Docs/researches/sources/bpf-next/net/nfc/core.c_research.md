# Research: sources/bpf-next/net/nfc/core.c

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/nfc/core.c`
Main NFC core: device allocation/registration, power state, polling, target activation, data exchange, secure element management, rfkill integration, presence checking, and subsystem init/exit. It is the central state machine bridging low-level drivers, LLCP, and generic-netlink notifications.

Important symbols/configuration: global device list generation and mutex, `nfc_allocate_device()` / `nfc_register_device()` / `nfc_unregister_device()`, control paths like `nfc_dev_up/down()`, `nfc_start_poll()`, `nfc_activate_target()`, `nfc_data_exchange()`, `nfc_targets_found()`, secure-element APIs, and presence timer/work handlers. Initialization order in `nfc_init()` is `class_register` -> `nfc_genl_init` -> `rawsock_init` -> `nfc_llcp_init` -> `af_nfc_init`.

Dependencies/integration: depends on driver callbacks in `struct nfc_ops`, rfkill, LLCP helpers, raw sockets, the visible `af_nfc.c`, and many `nfc_genl_*` notification hooks from an unseen netlink implementation. Device release calls `nfc_genl_data_exit()` and frees per-device targets/SE state.

Risks/study notes: locking is mostly per-device `device_lock()`, with asynchronous timer/work paths for presence checks and user-visible notifications after state changes. Several operations intentionally reject work while `shutting_down`, polling, or with active targets, so lifecycle/state transitions are the main area to study.
