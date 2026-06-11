# Research: sources/bpf-next/drivers/net/ppp/ppp_mppe.c

Source group: `group-002703-3266af937140`
Grouped report: `Docs/researches/groups/group-002703-3266af937140_research.md`

## `sources/bpf-next/drivers/net/ppp/ppp_mppe.c`
Purpose: PPP MPPE encryption adapter implementing the PPP compressor ABI using ARC4 and SHA1-based rekeying per RFC 3078/3079.

Important symbols/configuration:
- `struct ppp_mppe_state` stores ARC4 context, master/session keys, key length, MPPE control bits, coherency count, mode flags, error budget, and stats.
- `mppe_rekey()` derives and installs a new session key.
- `mppe_compress()` actually encrypts PPP payloads and emits `PPP_COMP` plus MPPE overhead/coherency metadata.
- `mppe_decompress()` validates MPPE control bits and coherency count, handles stateless/stateful recovery, decrypts the protocol byte first for PFC reconstruction, then decrypts the rest.
- `ppp_mppe` advertises `comp_extra = MPPE_PAD`, which the generic layer uses for skb sizing.

Dependencies:
- Crypto helpers `arc4` and `sha1`.
- `fips_enabled` blocks allocator/init/module registration in FIPS mode.
- Shared PPP compressor registration hooks from `ppp_generic`.

Integration role:
- Loaded dynamically when CCP negotiates `CI_MPPE`; generic PPP uses it like a compressor, but it is semantically encryption rather than size reduction.

Risks:
- Stateful vs stateless modes have different coherency/rekey rules; loss handling is delicate.
- Uses RC4/MPPE legacy crypto; behavior is compatibility-driven, not modern-security-driven.
- Sanity-error accumulation eventually escalates to `DECOMP_FATALERROR`, intentionally tearing down CCP/LCP on repeated bogus input.
- Unsupported/unknown option bits are only partly handled here; parsing expectations also rely on `ppp_mppe.h` macros.

Study notes:
- `mppe_compress()` can return `-1`; `ppp_generic` treats that as “must drop” for MPPE/MPPC-style compressors.
- Rekey timing is driven by control bits and packet counters, not just explicit resets.
