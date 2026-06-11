# Research: sources/bpf-next/fs/lockd/xdr.h

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/lockd/xdr.h`
- Purpose: shared NLM wire-type declarations and classic decoder/encoder prototypes.
- Important symbols/config: defines wire-limit constants `SM_MAXSTRLEN`, `SM_PRIV_SIZE`, `NLM_MAXCOOKIELEN`, `NLM_MAXSTRLEN`; wire-status macros such as `nlm_granted`, `nlm_lck_denied`, `nlm_lck_blocked`; primary protocol structs are `nlm_lock`, `nlm_cookie`, `nlm_args`, `nlm_res`, and `nlm_reboot`.
- Dependencies/integration: included by XDR code and service procedure implementations; `struct nlm_lock` embeds a full `struct file_lock`, so protocol objects are directly coupled to VFS lock machinery.
- Risks: `struct nlm_lock` mixes wire fields (`caller`, `oh`, `svid`) with derived fields (`lock_start`, `lock_len`, `fl`), so callers must know which members are authoritative at each stage.
- Study notes: this header explains why many service paths can pass protocol objects directly into VFS lock helpers after a small amount of setup.
