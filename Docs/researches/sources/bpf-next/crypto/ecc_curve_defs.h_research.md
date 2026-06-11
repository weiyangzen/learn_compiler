# Research: sources/bpf-next/crypto/ecc_curve_defs.h

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/ecc_curve_defs.h`
- Purpose: static domain-parameter table for NIST P-192/P-256/P-384/P-521 and curve25519, packaged as `struct ecc_curve` instances.
- Important symbols/configuration: each curve defines generator coordinates, prime/order/coefficients, and `ndigits`; `curve25519` is partial here (`x`, `p`, `a`, no `y` or `n`) because it is not used like a short-Weierstrass curve in the visible code.
- Dependencies/integration: included directly by `ecc.c`; `ecc_get_curve()` and `ecc_get_curve25519()` hand out pointers to these objects.
- Risks/study notes: data layout is little-endian-by-u64 limb order, not byte-string order; `cp256c`-style Barrett precompute is not here, only NIST and curve25519 constants; this header is data-only, but its limb shapes explain why `ecc.c` chooses specific reduction functions.
