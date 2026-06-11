# Research: sources/bpf-next/drivers/net/ovpn/pktid.h

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/pktid.h`
**Purpose:** anti-replay constants, state structs, and packet-ID/AEAD IV helpers. **Important symbols/config:** `REPLAY_WINDOW_ORDER/SIZE`, `struct ovpn_pktid_xmit`, `struct ovpn_pktid_recv`, `ovpn_pktid_xmit_next()` with wraparound rejection via `-ERANGE`, and `ovpn_pktid_aead_write()` composing the 12-byte nonce from packet ID plus nonce tail. **Dependencies/integration:** depends on `proto.h` nonce-size constants; used by crypto packet formatting. **Risks/study notes:** IV uniqueness depends on never reusing a wrapped TX packet ID; `BUILD_BUG_ON` ties wire-format assumptions to compile-time constants.
