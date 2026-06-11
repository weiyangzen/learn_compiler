# Research: sources/bpf-next/drivers/s390/net/smsgiucv.c

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/net/smsgiucv.c`
- Purpose: core z/VM IUCV special-message driver that accepts `*MSG` paths, receives EBCDIC messages, and dispatches them to registered prefix callbacks.
- Important symbols/configuration: global callback list protected by `smsg_list_lock`; exported `smsg_register_callback()` / `smsg_unregister_callback()`; `smsg_handler` with `path_pending` and `message_pending`.
- Dependencies: uses IUCV APIs, `machine_is_vm()`, CP commands via `cpcmd()`, EBCDIC conversion macros, and a synthetic `device_driver` on `iucv_bus`.
- Integration role: common broker layer for other modules such as `smsgiucv_app.c`; also enables/disables SMSG delivery in z/VM during module init/exit.
- Risks: callback invocation happens while holding `smsg_list_lock`, so callbacks must not sleep and must stay lightweight; duplicate prefix registrations are not prevented; received buffer uses `GFP_ATOMIC | GFP_DMA`.
- Study notes: message matching is simple prefix compare on `buffer + 8`, after stripping sender from the first 8 bytes.
