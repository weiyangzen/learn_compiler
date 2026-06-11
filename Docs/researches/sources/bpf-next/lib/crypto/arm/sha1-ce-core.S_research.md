# Research: sources/bpf-next/lib/crypto/arm/sha1-ce-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm/sha1-ce-core.S`
- Purpose: SHA-1 transform using ARMv8 Crypto Extensions on 32-bit ARM, exported as `sha1_ce_transform`.
- Important symbols: `add_only` and `add_update` macros wrap `sha1h`, `sha1c`, `sha1p`, `sha1m`, `sha1su0`, and `sha1su1`; `.Lsha1_rcon` stores vectorized round constants.
- Dependencies/config: requires `.arch armv8-a` and `.fpu crypto-neon-fp-armv8`; byte-swaps inputs when `CONFIG_CPU_BIG_ENDIAN` is not set.
- Integration role: higher-priority SHA-1 accelerator than the generic NEON path, selected when SHA1 crypto instructions are available.
- Risks: relies on alternating `ta0/ta1` and `dg1a*/dg1b*` register aliases to keep the schedule and state in flight; easy to misread if tracing rounds manually.
- Study notes: compared with the NEON-only SHA-1 code, this file is much shorter because ARMv8 SHA instructions collapse large parts of the round logic and message expansion.
