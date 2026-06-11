# Research: sources/bpf-next/arch/s390/lib/uaccess.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/uaccess.c`
- Purpose: architecture-specific user-memory atomic compare-exchange helpers using storage keys and s390 compare-and-swap instructions.
- Important symbols: internal `__cmpxchg_key_small()` for subword operations with masking/retry, and exported `__cmpxchg_key1/2/4/8/16()`. `debug_user_asce()` is a `CONFIG_DEBUG_ENTRY` diagnostic that panics on incorrect user ASCE setup.
- Dependencies: user-access infrastructure, storage-key support (`spka`, `SKEY_REGION`, `skey_regions_initialize()`), exception-table macros, and s390 CAS instructions (`cs`, `csg`, `cdsg`).
- Integration role: provides fault-tolerant atomic operations on user memory under a specified storage key, including exception recovery via extable fixups.
- Risks: highly ABI- and machine-specific inline asm. The subword helper retries masked CAS up to `CMPXCHG_USER_KEY_MAX_LOOPS` and can return `-EAGAIN`; callers must be prepared for that. Correct restoration of `PAGE_DEFAULT_KEY` is critical.
- Study notes: this file is a good example of s390’s storage-key model interacting with user access, not just raw page permissions.
