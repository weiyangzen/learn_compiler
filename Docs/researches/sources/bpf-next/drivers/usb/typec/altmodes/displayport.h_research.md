# Research: sources/bpf-next/drivers/usb/typec/altmodes/displayport.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/typec/altmodes/displayport.h`
- Purpose: small wrapper header exposing `dp_altmode_probe()` / `dp_altmode_remove()` with a stubbed-out fallback.
- Important symbols: real prototypes when `CONFIG_TYPEC_DP_ALTMODE` is enabled; inline `-ENOTSUPP` / no-op stubs otherwise.
- Dependencies: assumes `struct typec_altmode` and `-ENOTSUPP` are available via includers.
- Integration role: lets other altmode drivers reuse the DP implementation without hard depending on link-time presence.
- Risk/study note: this is a compile-time indirection layer used by `nvidia.c`.
