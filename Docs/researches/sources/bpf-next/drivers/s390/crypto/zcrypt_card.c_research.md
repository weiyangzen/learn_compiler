# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_card.c

Source group: `group-003159-267af2e9bdd0`
Grouped report: `Docs/researches/groups/group-003159-267af2e9bdd0_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_card.c`
- Purpose: Lifecycle and sysfs support for `struct zcrypt_card` objects.
- Important symbols: Sysfs attrs `type`, `online`, and `load`; `online_store()` toggles logical card online state, emits AP uevents, and propagates the online/offline state to all child queues via `zcrypt_queue_force_online()`; allocation/refcount helpers `zcrypt_card_alloc/free/get/put`; `zcrypt_card_register()` adds the card to `zcrypt_card_list` and creates its sysfs group; `zcrypt_card_unregister()` removes the card and drops its ref.
- Dependencies/configuration: Uses AP card/device types, `zcrypt_list_lock`, `zcrypt_queue_force_online()`, and debug macros from `zcrypt_debug.h`.
- Integration role: This is the card-management side of the zcrypt registry used by `zcrypt_api.c` for queue selection and status queries.
- Risks: `online_store()` gathers queue pointers under spinlock and later emits uevents after lock release, relying on explicit queue refcounting to keep them alive. Logical online state is separate from hardware config/checkstop state, so userspace sees online only when both software and hardware allow it.
- Study notes: Card registration sets `zc->online = 1` by default; queue usability checks elsewhere still consider card config/checkstop status.
