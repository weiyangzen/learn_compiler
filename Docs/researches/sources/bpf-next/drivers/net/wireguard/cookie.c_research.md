# Research: sources/bpf-next/drivers/net/wireguard/cookie.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wireguard/cookie.c`
- Purpose: WireGuard MAC1/MAC2 cookie system for DoS mitigation, including cookie generation, validation, and encrypted cookie reply handling.
- Important symbols/config: `wg_cookie_checker_precompute_*()` derives static keyed hashes from public keys and fixed labels; `wg_cookie_validate_packet()` verifies MAC1, optionally MAC2, and ratelimits; `make_cookie()` binds the cookie to source IP and UDP source port plus a rotating secret; `wg_cookie_message_create()/consume()` implement encrypted cookie exchange with XChaCha20-Poly1305.
- Dependencies: BLAKE2s, XChaCha20-Poly1305, ratelimiter, message structs, peer/index helpers, IPv4/IPv6/UDP header access.
- Integration role: sits on the handshake path, protecting expensive cryptographic processing by requiring valid cookies under load.
- Risks/study notes: secret rotation is lazy and protected by `secret_lock`; peer cookie state uses its own RW semaphore. Validation result has four states, separating MAC failure, missing cookie, ratelimited cookie, and accepted cookie. Source address/port binding means NAT/endpoint changes naturally invalidate old cookies.
