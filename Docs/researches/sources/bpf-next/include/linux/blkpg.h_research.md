# Research: sources/bpf-next/include/linux/blkpg.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/blkpg.h`
Purpose: compatibility wrapper around partition-table ioctl definitions.

Important symbols/configuration: includes UAPI `blkpg.h`, and under `CONFIG_COMPAT` defines `struct blkpg_compat_ioctl_arg` for 32-bit/64-bit ioctl argument translation.

Dependencies: `linux/compat.h`, `uapi/linux/blkpg.h`.

Integration role: small ABI adapter used by compat ioctl code paths that need stable layout conversion.

Risks: only covers the ioctl argument wrapper, not broader partition logic; compat handlers must still translate pointed-to payloads correctly elsewhere.

Study notes: this is pure ABI glue, not partition-management logic.
