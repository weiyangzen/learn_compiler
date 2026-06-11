# Research: sources/bpf-next/include/net/ah.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/ah.h`
- Purpose: minimal internal support header for IPsec AH processing.
- Important symbols: `struct ah_data` carries full/truncated ICV lengths plus the `crypto_ahash *` transform; `ip_auth_hdr()` returns the AH header from an skb transport header.
- Dependencies/integration: depends on `sk_buff` layout and forward declarations for `crypto_ahash` and `ip_auth_hdr`; clearly intended for AH implementation code rather than generic networking users.
- Risks/study notes: almost all behavior lives elsewhere; this file is mainly ABI/layout glue. Any caller of `ip_auth_hdr()` must ensure transport header is already set correctly.
