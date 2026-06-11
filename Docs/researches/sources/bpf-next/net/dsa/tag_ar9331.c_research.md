# Research: sources/bpf-next/net/dsa/tag_ar9331.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_ar9331.c`
Purpose: DSA tag driver for Atheros AR9331’s 2-byte header inserted at frame head.

Important symbols/configuration: fixed header length/version (`AR9331_HDR_LEN`, `AR9331_HDR_VERSION`), bit masks for version, priority/type, `FROM_CPU`, reserved nibble, and port number. `ar9331_tag_xmit()` pushes a little-endian 16-bit header with version, CPU-origin bit, reserved bits, and destination port; `ar9331_tag_rcv()` validates version and rejects frames marked `FROM_CPU`.

Dependencies/integration: uses DSA helpers `dsa_user_to_port()` and `dsa_conduit_find_user()`, and registers through `module_dsa_tag_driver()` with `DSA_TAG_PROTO_AR9331`.

Risks: the reserved field behavior is hardware-quirky and documented as differing from AR8216; receive path assumes switch index 0 and only extracts port, not richer metadata; malformed header drops are silent except `netdev_warn_once()`.

Study notes: small, self-contained example of a fixed 2-byte in-band tagger.
