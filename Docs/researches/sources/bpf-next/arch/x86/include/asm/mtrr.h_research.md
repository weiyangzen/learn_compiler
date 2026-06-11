# Research: sources/bpf-next/arch/x86/include/asm/mtrr.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/mtrr.h`
- Purpose: x86 MTRR definitions and public management APIs.
- Key symbols/config: MTRR register masks (`MTRR_CAP_*`, `MTRR_DEF_TYPE_*`, `MTRR_PHYS*`), `struct mtrr_state_type`, add/del/query/save APIs under `CONFIG_MTRR`, compat ioctl structs and numbers.
- Dependencies/integration: used by PAT/memtype code, boot-time MTRR save/restore, guest/KVM MTRR state forcing, and compat ioctls.
- Risks: hardware memory-type control is subtle; config-disabled stubs commonly return `-ENODEV`, so callers must handle that. Compat structs/ioctl numbers are ABI.
- Study notes: important interplay point with PAT and KVM guest MTRR emulation via `guest_force_mtrr_state()`.
