# Research: sources/bpf-next/fs/xfs/scrub/attr.h

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/attr.h`

Purpose: Declares temporary xattr scrub/repair buffer state and helper APIs.

Important symbols/configuration:
- `struct xchk_xattr_buf` holds `usedmap`, `freemap`, salvage `name` buffer, and reusable `value` buffer with tracked size.
- Exposes `xchk_xattr_set_map` and `xchk_setup_xattr_buf`.

Dependencies/integration:
- Shared by scrub and repair implementations in `attr.c` and `attr_repair.c`.

Risks:
- Lifetime/cleanup is external; callers must use `sc->buf_cleanup`.
- `freemap` is optional per setup logic, so consumers must be careful when assuming it exists.

Study notes:
- This header is mostly shared scratch-state plumbing for attr validation and salvage.
