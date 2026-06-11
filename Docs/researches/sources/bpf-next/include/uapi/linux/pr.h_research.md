# Research: sources/bpf-next/include/uapi/linux/pr.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/pr.h`
- Purpose/integration: persistent reservation ioctl ABI, mainly for block/storage devices with SCSI-shaped status codes.
- Key symbols/deps: depends on `linux/types.h`; defines `enum pr_status`, `enum pr_type`, request structs (`pr_registration`, `pr_reservation`, `pr_preempt`, `pr_clear`, `pr_read_keys`, `pr_read_reservation`), flag `PR_FL_IGNORE_KEY`, and `IOC_PR_*` ioctls.
- Risks/study notes: pointer passing for read-keys is via integer field `keys_ptr`, so userspace must handle 32/64-bit pointer marshalling correctly; comments note the error model is inherited from SCSI.
