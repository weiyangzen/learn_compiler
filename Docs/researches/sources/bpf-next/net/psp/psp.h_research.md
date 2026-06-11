# Research: sources/bpf-next/net/psp/psp.h

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/psp/psp.h`
Purpose: internal shared declarations for the PSP subsystem.

Important symbols/configuration:
- Declares global device registry `psp_devs` and `psp_devs_lock`.
- Declares device lifecycle helpers (`psp_dev_free`, `psp_dev_check_access`, `psp_nl_notify_dev`) and association helpers.
- Inline refcount helpers `psp_dev_get/tryget/put()` centralize device lifetime handling.
- `psp_dev_is_registered()` asserts device lock ownership and checks `psd->ops`.

Dependencies:
- Depends on public `net/psp.h` types like `struct psp_dev`, `struct psp_assoc`, and parsed key structures.

Integration role:
- Internal contract across PSP core, socket, and netlink pieces.

Risks:
- Lifetime discipline is explicit and lock-order-sensitive; misuse of refcount helpers would affect unregister safety.

Study notes:
- Read alongside `psp_main.c` to understand ownership and locking assumptions.
