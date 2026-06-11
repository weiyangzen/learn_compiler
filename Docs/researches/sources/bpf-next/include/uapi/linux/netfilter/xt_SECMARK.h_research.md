# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_SECMARK.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_SECMARK.h`
Purpose: target payload for assigning LSM security marks. Important symbols: `SECMARK_MODE_SEL`, `SECMARK_SECCTX_MAX`, two struct revisions with `mode`, `secctx`, `secid`. Integration role: bridges userspace rule language to kernel security labeling; risks/study notes: revision changed field order, so consumers must use correct revision.
