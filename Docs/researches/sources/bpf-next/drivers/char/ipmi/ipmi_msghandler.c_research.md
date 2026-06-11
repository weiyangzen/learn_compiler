# Research: sources/bpf-next/drivers/char/ipmi/ipmi_msghandler.c

Source group: `group-001085-bab8cddaa7a4`
Grouped report: `Docs/researches/groups/group-001085-bab8cddaa7a4_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_msghandler.c`
- **Purpose:** Core IPMI message router for the stack. It owns interface/user lifetime, request formatting, response matching, event delivery, BMC registration, periodic timeout handling, and panic-path behavior.
- **Important symbols/config:** `struct ipmi_smi`, `struct ipmi_user`, `struct seq_table`, `struct bmc_device`; module params include `panic_op`, `maintenance_mode_timeout_ms`, `default_retry_ms`, `default_maintenance_retry_ms`, `default_max_retries`, `max_users`, and `max_msgs_per_user`. `IPMI_TIMEOUT_TIME`, `IPMI_REQUEST_EV_TIME`, and `IPMI_DYN_DEV_ID_EXPIRY` drive retry/event/BMC refresh timing.
- **Dependencies:** Uses Linux driver core, workqueues, timers, panic notifier, sysfs/platform-device APIs, RCU, and the exported IPMI UAPI/kernel interfaces from `<linux/ipmi*.h>`. It expects lower-layer `ipmi_smi_handlers` implementations to provide send/poll/watch/maintenance hooks.
- **Integration role:** This is the hub every SMI backend plugs into via `ipmi_add_smi()`/`ipmi_unregister_smi()`. Upper modules create `ipmi_user`s, send via `ipmi_request_*()`, register command/event consumers, and receive callbacks through queued `smi_work`.
- **Risks:** Very concurrency-heavy: mixed mutex/spinlock/RCU/refcount usage, panic special-casing, and requeue semantics make lifetime bugs plausible. `null_user_handler` is reused for synchronous internal fetches (device ID/GUID/channel scan), so unexpected inbound traffic during those windows is sensitive. Sequence-slot exhaustion returns `-EAGAIN`; maintenance mode and shutdown state can reject traffic.
- **Study notes:** Follow the flow `ipmi_request_settime()` -> `i_ipmi_request()` -> `i_ipmi_req_*()` -> `smi_send()` for transmit, and `ipmi_smi_msg_received()` -> `handle_one_recv_msg()` for receive. The BMC/sysfs side hangs off `__bmc_get_device_id()` and `__ipmi_bmc_register()`. Panic handling is separate: `panic_event()` flips `run_to_completion` and uses `_ipmi_panic_request_and_wait()`.
