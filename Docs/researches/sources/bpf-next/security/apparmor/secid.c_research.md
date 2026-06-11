# Research: sources/bpf-next/security/apparmor/secid.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/apparmor/secid.c`
Purpose: manages AppArmor security IDs (`secid`) and secctx conversions for LSM interoperability.

Important symbols/configuration:
- `aa_secids` is an `xarray` mapping secid -> `aa_label *`, starting at `AA_FIRST_SECID = 2`.
- Conversion APIs: `apparmor_secid_to_secctx`, `apparmor_lsmprop_to_secctx`, `apparmor_secctx_to_secid`, `apparmor_release_secctx`.
- Allocation/free: `aa_alloc_secid`, `aa_free_secid`.

Dependencies:
- Uses AppArmor label parsing/printing against `root_ns`, LSM `lsm_context`/`lsm_prop`, and xarray locking.

Integration role:
- Provides the LSM-facing secid/secctx bridge used by generic security infrastructure and cross-LSM consumers.

Risks:
- Comments note labels are not pinned by secid refs; lifetime depends on label replacement/free logic staying correct.
- `apparmor_secctx_to_secid()` parses a label but visible code does not drop the returned label ref after reading `label->secid`, so lifetime/refcount behavior should be checked in surrounding APIs.

Study notes:
- `apparmor_display_secid_mode` toggles whether printable secctx includes mode flags.
- Replacement semantics are intended to preserve secid identity across label replacement.
