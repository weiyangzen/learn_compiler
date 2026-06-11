# Research: sources/bpf-next/include/uapi/linux/sev-guest.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/sev-guest.h`
- Purpose: userspace ioctl ABI for AMD SEV-SNP guest attestation reports and derived-key requests.
- Important symbols/config: `snp_report_req/resp`, `snp_derived_key_req/resp`, `snp_guest_request_ioctl`, `snp_ext_report_req`, request ioctls `SNP_GET_*`, and error-composition macros `SNP_GUEST_ERR(...)`.
- Dependencies/integration: guest userspace passes request/response buffer addresses to the SEV guest driver; error split distinguishes VMM vs firmware failures.
- Risks: the header uses `GENMASK_ULL` and `u64`-style macro casts without including the headers that define them in the visible snippet, so inclusion order matters elsewhere. Reserved bytes must be zeroed.
- Study notes: `msg_version` must be non-zero, and the driver ABI is pointer-based through `req_data`/`resp_data`.
