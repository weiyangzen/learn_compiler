# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_amanda.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_amanda.h`
Narrow helper/NAT interop header for the Amanda protocol conntrack helper.

- Important symbols: `nf_nat_amanda_hook_fn` typedef and RCU hook pointer `nf_nat_amanda_hook`.
- Dependencies: netfilter core, skb, and conntrack expectation support.
- Integration role: conntrack helper code can call into a NAT helper if present without directly depending on it; the RCU function pointer is the decoupling mechanism.
- Risks: call sites must respect RCU and the fact that the hook may be absent. ABI is protocol-specific and positional, so argument misuse would be hard to detect.
- Study notes: pattern matches other protocol helper headers like FTP/IRC.
