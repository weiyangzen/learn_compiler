# Research: sources/bpf-next/include/uapi/linux/target_core_user.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/target_core_user.h`
Purpose: shared userspace/kernel ABI for TCMU ring-based SCSI command delivery. Important symbols: ring design comments, `tcmu_mailbox`, opcode helpers on `len_op`, packed `tcmu_cmd_entry`/`tcmu_tmr_entry`, capability flags, and generic-netlink command/attribute enums; depends on `<linux/types.h>`, `<linux/uio.h>`, and `__DECLARE_FLEX_ARRAY` from included UAPI headers. Integration role: user-space storage backends mmap the mailbox/ring/data region, process SCSI and TMR entries, and coordinate with kernel via UIO/genl. Risks/study: packed/flexible layout is central, command completion updates ring tail in shared memory, and low opcode bits are multiplexed with aligned lengths.
