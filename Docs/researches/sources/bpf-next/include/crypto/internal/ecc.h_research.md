# Research: sources/bpf-next/include/crypto/internal/ecc.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/ecc.h`
Core ECC internal ABI: curve digit constants, raw ECDSA signature layout, endian conversion helpers, public-key/private-key validation, key generation, ECDH shared secret, point allocation, and low-level VLI arithmetic hooks. It depends on `ecc_curve.h` and unaligned access, and integrates underneath ECDH/ECDSA templates (`ecdsa_x962_tmpl`, `ecdsa_p1363_tmpl`). Risks are high: unusual limb format/endian rules, curve-specific digit counts, and constant-time arithmetic expectations; study the documented raw signature and `ecc_swap_digits()` conventions first.
