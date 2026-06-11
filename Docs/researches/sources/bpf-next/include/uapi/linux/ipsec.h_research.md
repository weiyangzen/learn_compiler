# Research: sources/bpf-next/include/uapi/linux/ipsec.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ipsec.h`
Purpose: small UAPI shim for IPsec policy/mode constants used with PF_KEY/KAME-style tooling. Important symbols: wildcard protocol/port constants, enums for `IPSEC_MODE_*`, `IPSEC_DIR_*`, policy and security level values, plus replay/request-id bounds. Dependencies/integration: includes `<linux/pfkeyv2.h>` and acts as constant vocabulary for policy management rather than full struct ABI. Risks/study notes: header is intentionally minimal and legacy-oriented; real behavior depends on PF_KEY/XFRM code not shown here.
