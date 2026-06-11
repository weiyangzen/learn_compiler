# Research: sources/bpf-next/net/devlink/sh_dev.c

Source group: `group-004055-d11aa960f609`
Grouped report: `Docs/researches/groups/group-004055-d11aa960f609_research.md`

## `sources/bpf-next/net/devlink/sh_dev.c`
- Purpose: adds a shared-devlink facility keyed by a string identifier, allowing multiple callers to reuse one devlink instance and one driver-private storage block.
- Important symbols/config:
  - Global state: `shd_list` and `shd_mutex`.
  - `struct devlink_shd` embeds metadata (`id`, `refcount`, `priv_size`) and a flexible aligned `priv[]` payload.
  - Lifecycle helpers:
    - `devlink_shd_lookup()`
    - `devlink_shd_create()` allocates underlying devlink via `__devlink_alloc()`, duplicates ID, registers it, and links it globally.
    - `devlink_shd_destroy()` unregisters and frees.
  - Public API:
    - `devlink_shd_get()` returns existing or newly created shared instance and checks that all sharers use identical `ops`, `priv_size`, and `driver`.
    - `devlink_shd_put()` drops ref and destroys on zero.
    - `devlink_shd_get_priv()` returns the shared private tail buffer.
- Dependencies: `net/devlink.h`, `devl_internal.h`, `__devlink_alloc()`, `devl_register/unregister()`, `init_net`, mutex/refcount/list helpers.
- Integration role:
  - Provides a subsystem-level sharing primitive for cases where multiple devices/functions should map to one devlink identity, using a driver-defined string key.
- Risks:
  - Global sharing is string-keyed; correctness depends on stable unique IDs and all callers agreeing on ops/private layout.
  - Registration happens during create before insertion into `shd_list`; failures after registration would need careful unwinding, though only ID allocation failure is visible here.
  - Shared instance lifetime is entirely refcount-based under one mutex; callers must pair `get/put` correctly.
- Study notes: this is isolated from the rest of the devlink object-specific files; it is infrastructure for instance ownership/lifetime rather than netlink command handling.
