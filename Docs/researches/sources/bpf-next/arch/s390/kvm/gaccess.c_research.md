# Research: sources/bpf-next/arch/s390/kvm/gaccess.c

Source group: `group-000871-bda5440d6dec`
Grouped report: `Docs/researches/groups/group-000871-bda5440d6dec_research.md`

## `sources/bpf-next/arch/s390/kvm/gaccess.c`
Implements guest memory translation and access semantics for s390 KVM: ASCE selection, DAT walks, key protection, low-address protection, guest logical/real/absolute access, cmpxchg-with-key, and VSIE shadow fault construction.

Important symbols/configuration:
- Locking for IPTE synchronization: `ipte_lock_*()`, `ipte_unlock_*()`, `ipte_lock_held()`.
- Address-space selection: `ar_translation()`, `get_vcpu_asce()`.
- Exception shaping: `trans_exc_ending()`, `trans_exc()`, `enum prot_type`.
- Core translation engine: `guest_translate_gva()` and `guest_range_to_gpas()`.
- Access helpers:
  - `access_guest_abs_with_key()`
  - `access_guest_with_key()`
  - `access_guest_real()`
  - `cmpxchg_guest_abs_with_key()`
  - `guest_translate_address_with_key()`
  - `check_gva_range()` / `check_gpa_range()`
- Storage-key aware copying uses `mvcos_key()` and fault-in callbacks.
- Shadow fault path: `walk_guest_tables()`, `_gaccess_do_shadow()`, `gaccess_shadow_fault()`.

Dependencies and integration role:
- Uses `dat.h` entry/table helpers, `faultin.h` page pinning, and `gmap.h` mapping/shadow APIs.
- Called by instruction emulation, diagnose handling, debug/per logic, and shadow-gmap machinery.
- Encapsulates architectural DAT/key semantics so higher-level handlers can request reads/writes without reimplementing translation.

Risks:
- Translation logic is architecture-dense; errors in ASCE type checks, EDAT handling, or protection propagation would misinject exceptions.
- `access_guest_with_key()` deliberately bypasses software key checks during translation and relies on hardware move instructions later; that split is efficient but non-obvious.
- Shadow-fault path mixes MMU invalidation checks, host/guest reverse mappings, and PGSTE/CRSTE updates under multiple locks.

Study notes:
- Separate the file mentally into three parts: translation/protection, actual copying/cmpxchg, and shadow page-table construction.
- `guest_translate_gva()` and `walk_guest_tables()` are parallel but not identical: one computes architectural translation for access, the other pins guest page-table pages for shadowing.
- Watch the distinction between guest logical, effective, real, and absolute addresses throughout.
