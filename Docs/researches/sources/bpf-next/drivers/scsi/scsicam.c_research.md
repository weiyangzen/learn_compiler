# Research: sources/bpf-next/drivers/scsi/scsicam.c

Source group: `group-003277-a8fac4fe922f`
Grouped report: `Docs/researches/groups/group-003277-a8fac4fe922f_research.md`

## `sources/bpf-next/drivers/scsi/scsicam.c`
Purpose: legacy SCSI CAM/BIOS geometry helpers used for partition-table parsing and `HDIO_GETGEO`-style CHS reporting.

Important symbols/configuration:
- `scsi_bios_ptable()` reads sector 0 from `gendisk->part0->bd_mapping` and copies the 66-byte MBR partition table region at offset `0x1be`.
- `scsi_partsize()` parses DOS partition entries, picks the partition with the largest ending cylinder, and infers `[heads, sectors, cylinders]` if logical and physical end addresses match.
- `setsize()` computes a near-optimal INT 13h mapping bounded by 1024 cylinders and 62 sectors/track.
- `scsicam_bios_param()` is the exported public helper: partition-table inference first, then synthesized geometry fallback, then oversized-disk fallback geometries (`255/63` or `64/32`).

Dependencies:
- Block cache/pagecache read path via `read_mapping_folio()`.
- DOS partition structures from `<linux/msdos_partition.h>`.
- Unaligned helpers for MBR fields.

Integration role:
- Called by disk drivers such as `sd.c` when host-specific BIOS geometry is unavailable.
- Pure helper module; no device registration or state.

Risks:
- Assumes MBR partitioning and DOS CHS semantics; GPT/modern media do not provide meaningful geometry.
- Uses raw cast for boot signature check (`*(unsigned short *)(buf + 64)`), though data is copied into kmalloc memory so alignment is usually safe on common architectures; still older style than the rest of the file.
- Geometry is advisory/compatibility-only, not actual physical layout.

Study notes:
- `geom` ordering differs by comment/function: `scsi_partsize()` documents `[hds, cylinders, sectors]` but assigns `geom[0]=heads`, `geom[1]=sectors`, `geom[2]=cylinders`; `scsicam_bios_param()` and `sd_getgeo()` use the latter convention.
