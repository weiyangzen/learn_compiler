# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_tftp.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_tftp.h`
- Purpose: TFTP helper and NAT hook declarations.
- Key symbols: `TFTP_PORT`, `tftphdr`, opcode constants, `nf_nat_tftp_hook_fn`, `nf_nat_tftp_hook`.
- Dependencies/integration: helper creates expectations for data ports and lets NAT helper adjust request handling.
- Risks/study notes: TFTP is lockstep and UDP-based, so expectation correctness is the main integration concern.
