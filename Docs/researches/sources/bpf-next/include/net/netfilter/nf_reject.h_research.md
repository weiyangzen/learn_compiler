# Research: sources/bpf-next/include/net/netfilter/nf_reject.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_reject.h`
Contains a single inline policy helper, `nf_reject_verify_csum()`, that tells reject code whether it makes sense to verify a transport checksum for a protocol. It explicitly declines checksum verification for protocols with optional, alternate, or partial integrity schemes, so callers must not treat `true` as “checksum already valid,” only as “verification is applicable.”
