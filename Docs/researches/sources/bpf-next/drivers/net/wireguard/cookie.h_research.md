# Research: sources/bpf-next/drivers/net/wireguard/cookie.h

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wireguard/cookie.h`
- Purpose: declarations and state structs for the cookie subsystem.
- Important symbols/config: `struct cookie_checker` stores the rotating device secret and precomputed device keys; `struct cookie` stores a peer’s latest cookie, last sent MAC1, decryption keys, validity flag, and birthdate; `enum cookie_mac_state` exposes validation outcomes.
- Dependencies: `messages.h`, rwsems, and forward declarations of `wg_peer`/`wg_device`.
- Integration role: shared interface between handshake/message processing code and the cookie subsystem.
- Risks/study notes: lifecycle matters: `wg_cookie_checker_precompute_device_keys()` depends on the device static identity already being present, while peer precompute depends on remote static key availability.
