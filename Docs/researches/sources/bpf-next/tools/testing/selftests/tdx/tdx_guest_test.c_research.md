# Research: sources/bpf-next/tools/testing/selftests/tdx/tdx_guest_test.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tdx/tdx_guest_test.c`
Purpose: verifies that `/dev/tdx_guest` returns a TDREPORT whose embedded `REPORTDATA` matches the user-supplied request buffer. Important symbols are the local struct layouts (`tdreport_type`, `reportmac`, `td_info`, `tdreport`), ioctl `TDX_CMD_GET_REPORT0`, device path `TDX_GUEST_DEVNAME`, and `TEST(verify_report)` from the kselftest harness. Integration role: guest-side attestation ABI smoke test, mainly validating report structure interpretation and ioctl plumbing. Risks/study notes: struct layout assumptions must match the kernel ABI exactly; there is no explicit size/assert check, so header or packing drift would cause subtle failures.
