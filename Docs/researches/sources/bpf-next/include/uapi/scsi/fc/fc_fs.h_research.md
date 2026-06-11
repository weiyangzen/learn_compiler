# Research: sources/bpf-next/include/uapi/scsi/fc/fc_fs.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/scsi/fc/fc_fs.h`
- Purpose: Core Fibre Channel framing/signalling UAPI: frame header format, payload/frame size constants, routing/type enums, well-known fabric addresses, frame-control bits, and basic link reject/accept payloads.
- Important symbols/config: `struct fc_frame_header` with fixed `FC_FRAME_HEADER_LEN`; payload/frame bounds `FC_MAX_PAYLOAD`, `FC_MIN_MAX_PAYLOAD`, `FC_MAX_FRAME`; routing control enum `fc_rctl` with `FC_RCTL_NAMES_INIT`; type enum `fc_fh_type` with `FC_TYPE_NAMES_INIT`; `fh_f_ctl` bit macros; reject payloads `fc_ba_acc`, `fc_ba_rjt`, `fc_pf_rjt`.
- Dependencies: only `<linux/types.h>`. Everything is plain UAPI with explicit big-endian types on multibyte header fields.
- Integration role: foundational header for any FC code parsing or constructing frames. Other FC UAPI headers conceptually build on these constants, especially frame types, payload sizing, and common timeout defaults.
- Risks: `fh_d_id`, `fh_s_id`, and `fh_f_ctl` are byte arrays rather than integer fields, so callers must manage byte order manually. Several enum lists are marked incomplete, so code must not assume exhaustive coverage.
- Study notes: treat this as the FC “wire envelope” header. The comments around `R_CTL`, `TYPE`, and `F_CTL` are the quickest path to understanding how higher-level ELS/CT/name-service payloads are classified.
