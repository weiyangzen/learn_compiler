# Research: sources/bpf-next/arch/s390/kvm/gaccess.h

Source group: `group-000871-bda5440d6dec`
Grouped report: `Docs/researches/groups/group-000871-bda5440d6dec_research.md`

## `sources/bpf-next/arch/s390/kvm/gaccess.h`
Public interface for guest memory access and translation helpers, plus inline helpers for lowcore, logical-to-effective conversion, and real-to-absolute prefix handling.

Important symbols/configuration:
- Address conversion inlines: `_kvm_s390_real_to_abs()`, `kvm_s390_real_to_abs()`, `_kvm_s390_logical_to_effective()`, `kvm_s390_logical_to_effective()`.
- Public modes: `enum gacc_mode { GACC_FETCH, GACC_STORE, GACC_IFETCH }`.
- High-level APIs: `write_guest*`, `read_guest*`, `access_guest_*`, `guest_translate_address_with_key()`, `check_*_range()`, `cmpxchg_guest_abs_with_key()`.
- Lowcore-specific accessors: `put_guest_lc`, `write_guest_lc()`, `read_guest_lc()`.
- Shadow-fault metadata: `union mvpg_pei`, `gaccess_shadow_fault()`.

Dependencies and integration role:
- Sits above `gaccess.c` and is included by instruction/intercept/debug code.
- Encodes a major contract: positive returns are guest program-interruption codes, negative returns are host/kernel failures.

Risks:
- Several helpers intentionally bypass protection checks (`*_lc`, `*_abs`, `*_real`); callers must choose the right API.
- Inline wrappers use current PSW key/addressing mode, so misuse in the wrong context can produce guest-visible semantic bugs.

Study notes:
- The comments are important here: they distinguish instruction emulation use cases where no partial guest write is allowed from raw-copy helpers where partial writes are acceptable.
- `GACC_IFETCH` is semantically distinct from plain fetch because instruction access may use primary space in some PSW states.
