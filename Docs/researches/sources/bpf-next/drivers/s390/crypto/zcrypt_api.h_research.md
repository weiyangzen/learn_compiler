# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_api.h

Source group: `group-003159-267af2e9bdd0`
Grouped report: `Docs/researches/groups/group-003159-267af2e9bdd0_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_api.h`
- Purpose: Public internal header for the zcrypt API layer, defining core structs, constants, exported helpers, and the queue/card operation table.
- Important symbols: Device type constants through `ZCRYPT_CEX7`; retry constants `TRACK_AGAIN_*`; xflags `ZCRYPT_XFLAG_USERSPACE` and `ZCRYPT_XFLAG_NOMEMALLOC`; `struct zcrypt_ops` callback table for RSA, CCA CPRB, EP11 CPRB, and RNG operations; `struct zcrypt_card` and `struct zcrypt_queue` state objects; iteration macros `for_each_zcrypt_card` / `for_each_zcrypt_queue`; inline `z_copy_from_user()` / `z_copy_to_user()` that abstract kernel-vs-userspace buffers.
- Dependencies/configuration: Includes `asm/zcrypt.h`, `ap_bus.h`, and `asm/debug.h`. Declares exported globals like `zcrypt_list_lock`, `zcrypt_card_list`, and `zcrypt_mempool_threshold`.
- Integration role: Shared contract across zcrypt core, card/queue management, and message-type implementations.
- Risks: Hardware type list stops at `ZCRYPT_CEX7` here, while other files already mention CEX8; consumers must not assume this enum is exhaustive for all newer code paths. `z_copy_*` helpers bypass usercopy checks when `userspace == false`, so callers must set that flag correctly.
- Study notes: This header shows the separation between card-wide policy (`zcrypt_card`) and queue-specific execution (`zcrypt_queue` with `ops`).
