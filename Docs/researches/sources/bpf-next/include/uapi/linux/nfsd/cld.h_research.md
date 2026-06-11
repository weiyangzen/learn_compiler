# Research: sources/bpf-next/include/uapi/linux/nfsd/cld.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfsd/cld.h`
Purpose: upcall message ABI between kernel nfsd and `nfsdcld` client-tracking daemon. Important symbols: upcall version, `cld_command`, packed `cld_name`, `cld_princhash`, `cld_clntinfo`, `cld_msg{,_v2,_hdr}`. Integration role: kernel asks userspace to create/remove/check client records and manage grace periods. Risks/study notes: packed structs and versioned unions are wire ABI; v2 extends messages with Kerberos principal hash.
