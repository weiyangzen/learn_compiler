# Research: sources/bpf-next/include/linux/ceph/ceph_debug.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/ceph/ceph_debug.h`
Purpose: Ceph-specific debug/print wrappers that optionally include file/line and client identity context. Important symbols are `dout`, `doutc`, and the `pr_*_client` macros that prefix messages with fsid and auth global ID. Dependencies are kernel logging, `KBUILD_MODNAME`, and client structures exposing `fsid` and `monc.auth->global_id`; integration role is consistent diagnostics across the Ceph client stack. Risk/study note: some macros dereference deep client fields, so they assume those subobjects are already initialized.
