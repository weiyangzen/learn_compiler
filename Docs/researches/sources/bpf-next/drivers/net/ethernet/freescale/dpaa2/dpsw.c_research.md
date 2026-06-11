# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpsw.c

Source group: `group-002452-2ba28b968c42`
Grouped report: `Docs/researches/groups/group-002452-2ba28b968c42_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpsw.c`
- Purpose: host-side MC client implementation for DPSW control and configuration.
- Important symbols: helper `build_if_id_bitmap()`, object/session functions, interface and VLAN/FDB operations, control-if operations, ACL preparation/add/remove, reflection support, and API version query.
- Dependencies: `<linux/fsl/mc.h>`, `dpsw.h`, `dpsw-cmd.h`; uses the bitfield helpers and packed request/response layouts extensively.
- Integration role: translates higher-level switch configuration calls into MC commands; this is the executable half of the API defined by `dpsw.h`.
- Risks: `build_if_id_bitmap()` silently ignores interface IDs `>= DPSW_MAX_IF` and truncates to at most `DPSW_MAX_IF` entries. Several paths reverse MAC-byte order when talking to firmware, which is easy to break if copied incorrectly. `dpsw_ctrl_if_set_pools()` ORs into `backup_pool_mask` without an explicit zero-init of the field beyond the zeroed command object.
- Study notes: the file is mostly boilerplate, but three areas deserve extra attention: interface bitmap encoding, MAC endianness/reversal for FDB commands, and ACL key preparation into DMA-visible memory.
