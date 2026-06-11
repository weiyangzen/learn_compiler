# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_devlink.c

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_devlink.c`
- Devlink support for BNGE: alloc/free/register hooks and a fairly rich `info_get` implementation that reports DSN, VPD board IDs/serials, ASIC identifiers, running/stored firmware package versions, and HWRM API versioning.
- Key symbols are `bnge_devlink_alloc/free/register/unregister`, `bnge_devlink_info_get`, `bnge_vpd_read_info`, and the helper `bnge_dl_info_put`. It uses both cached `ver_resp` from HWRM version-get and fresh `bnge_hwrm_nvm_dev_info()` queries.
- Depends on PCI VPD helpers, devlink core, unaligned helpers for DSN formatting, and HWRM library calls. Integration role is management-plane metadata exposure initialized during core probe.
- Risks/study notes: `bnge_dl_info_put()` explicitly suppresses NCSI/ROCE keys despite building version strings for them; fixed-size string handling uses `strncat`/`snprintf`, so version truncation is possible but bounded; stored firmware reporting depends on a firmware flag check.
