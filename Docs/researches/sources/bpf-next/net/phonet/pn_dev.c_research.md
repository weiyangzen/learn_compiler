# Research: sources/bpf-next/net/phonet/pn_dev.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/phonet/pn_dev.c`
Purpose: per-netns Phonet device/address/route registry, plus device-event handling and proc/net registration.

Important symbols/configuration:
- `struct phonet_net` contains `pndevs` and a 64-entry route table.
- `phonet_device_get()`, `phonet_address_add()`, `phonet_address_del()`, `phonet_address_get()`, `phonet_address_lookup()` manage device-local addresses.
- `phonet_route_add()`, `phonet_route_del()`, `phonet_route_get_rcu()`, `phonet_route_output()` manage 6-bit destination routes.
- `phonet_device_autoconf()` invokes device private ioctl `SIOCPNGAUTOCONF`.
- `phonet_device_notify()` reacts to register/unregister events; unregister also purges routes.
- `phonet_device_init()` / `phonet_device_exit()` wire per-net state, proc entries, rtnetlink registration, and netdevice notifier registration.

Dependencies:
- Uses `pn_netlink.c` notification helpers and Phonet proc seq ops from `socket.c`.

Integration role:
- This is the authoritative address and route database for the whole Phonet stack; transmit and receive paths query it constantly.

Risks:
- Address bitmap logic uses `addr >> 2`, reflecting 6-bit address semantics; callers must already validate low bits.
- Lifetime is split across RCU, list locks, route locks, and external `dev_put()` responsibilities.

Study notes:
- The route table is intentionally tiny and indexed by 6-bit Phonet address space, which simplifies many later lookups.
