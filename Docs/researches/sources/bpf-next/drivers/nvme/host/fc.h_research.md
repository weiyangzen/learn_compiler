# Research: sources/bpf-next/drivers/nvme/host/fc.h

Source group: `group-002933-7944fe48cebd`
Grouped report: `Docs/researches/groups/group-002933-7944fe48cebd_research.md`

## `sources/bpf-next/drivers/nvme/host/fc.h`

Purpose: shared FC-NVMe link-service helpers and validation constants used by host and target transport code.

Important symbols/configuration:
- `union nvmefc_ls_requests` and `union nvmefc_ls_responses` provide aligned storage for all supported FC-NVMe LS payload variants.
- `validation_errors[]` and `nvmefc_ls_names[]` are the local decode tables for request/response validation and logging.
- Helpers:
  - `nvme_fc_format_rsp_hdr` builds the common ACC/RJT header.
  - `nvme_fc_format_rjt` formats an LS reject payload.
  - `nvmefc_fmt_lsreq_discon_assoc` formats Disconnect Association requests.
  - `nvmefc_vldt_lsreq_discon_assoc` validates Disconnect Association request layout and legacy scope encoding.

Dependencies:
- FC-NVMe descriptor/layout types from the public FC/NVMe headers included by users of this header.
- Endianness helpers such as `cpu_to_be32`, `cpu_to_be64`, and `fcnvme_lsdesc_len`.

Integration role:
- `fc.c` uses these helpers to build outbound disconnect requests, reject unsupported inbound LS requests, and stringify validation failures.
- The header is the small shared protocol utility layer between host transport implementation and any peer code using the same FC-NVMe LS structures.

Risks:
- `validation_errors` and `nvmefc_ls_names` are plain `static char *` arrays in a header, so each includer gets a separate writable definition; acceptable internally, but not ideal API hygiene.
- `nvme_fc_format_rjt` passes `FCNVME_LSDESC_RQST` as the response LS command to `nvme_fc_format_rsp_hdr`; that is notable because the helper name suggests an LS RJT response, so this is worth checking against FC-NVMe encoding expectations.
- Validation only covers visible fields; semantic checks beyond descriptor tags/lengths are left to callers.

Study notes:
- This file is protocol glue, not transport policy.
- The `VERR_*` enum values are used as indexes, so ordering is part of the implicit ABI inside this subsystem.
