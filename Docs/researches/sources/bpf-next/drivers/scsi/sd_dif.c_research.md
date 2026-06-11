# Research: sources/bpf-next/drivers/scsi/sd_dif.c

Source group: `group-003277-a8fac4fe922f`
Grouped report: `Docs/researches/groups/group-003277-a8fac4fe922f_research.md`

## `sources/bpf-next/drivers/scsi/sd_dif.c`
Purpose: configures block-layer integrity metadata exchange (DIF/DIX/T10 PI) for SCSI disks.

Important symbols/configuration:
- `sd_dif_config_host()` populates `queue_limits.integrity` based on disk protection type, HBA DIF/DIX capabilities, guard type, and ATO support.
- Chooses integrity checksum type from `scsi_host_get_guard()`: IP checksum vs CRC.
- Sets `BLK_INTEGRITY_REF_TAG`, `BLK_INTEGRITY_DEVICE_CAPABLE`, `metadata_size`, `pi_tuple_size`, and optional application-tag `tag_size`.

Dependencies:
- Block integrity API and T10 PI tuple definitions.
- SCSI host helpers `scsi_host_dif_capable()` / `scsi_host_dix_capable()`.

Integration role:
- Invoked from `sd_config_protection()` during disk revalidation; it prepares queue limits before they are committed.
- Complements `sd_setup_protect_cmnd()` in `sd.c`, which later encodes per-command protection operations.

Risks:
- Behavior depends on nuanced combinations of host DIF capability, host DIX capability for type 0 fallback, device `protection_type`, and disk `ATO` bit.
- If `ATO` is absent, the function returns before setting `tag_size` for device-capable integrity, which is intentional but easy to misread.

Study notes:
- This file is configuration-only; it does not build protection CDB fields itself.
- The fallback `!dix && host supports type0 DIX` path effectively enables metadata transport without device-side PI checking.
