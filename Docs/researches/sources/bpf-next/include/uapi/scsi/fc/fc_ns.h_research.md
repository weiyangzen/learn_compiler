# Research: sources/bpf-next/include/uapi/scsi/fc/fc_ns.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/scsi/fc/fc_ns.h`
- Purpose: Name Server (directory service) UAPI for FC Common Transport subtype 2, including request codes and request/response object layouts.
- Important symbols/config: `FC_NS_SUBTYPE`; request enum `fc_ns_req`; port type enum `fc_ns_pt`; object structs `fc_ns_fid`, `fc_ns_fts`, `fc_ns_ff`, `fc_ns_gid_pt`, `fc_ns_gid_ft`, `fc_ns_rft_id`, `fc_ns_rn_id`, `fc_ns_rsnn`, `fc_ns_rspn`, `fc_ns_rff_id`; `FC_NS_FID_LAST` marks terminal response entries.
- Dependencies: only `<linux/types.h>`. Designed to sit after CT headers from `fc_gs.h`.
- Integration role: shared ABI for FC discovery/registration operations: port/node name lookup, symbolic name registration, FC-4 type/features registration, and port listing by type.
- Risks: multiple structs use flexible arrays and `__packed__`, so callers must compute total sizes carefully. `fc_ns_fts`/`fc_ns_ff` expose dense bitmaps, making endian/bit-index handling easy to misuse.
- Study notes: organize by object pattern rather than opcode list: ID object, FC-4 type bitmap, name-bearing variable-length structs, then registration wrappers.
