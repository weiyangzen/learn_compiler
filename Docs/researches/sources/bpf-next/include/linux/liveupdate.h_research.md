# Research: sources/bpf-next/include/linux/liveupdate.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/liveupdate.h`
- Purpose: API surface for a newer “live update orchestrator” that preserves/restores file-backed and shared FLB state across kernel transitions.
- Important symbols: `struct liveupdate_file_op_args`, `liveupdate_file_ops`, `liveupdate_file_handler`, `liveupdate_flb_op_args`, `liveupdate_flb_ops`, `luo_flb_private_state`, `luo_flb_private`, `liveupdate_flb`; registration and FLB lookup APIs.
- Dependencies/integration: uses module refs, lists, mutexes, rwsem/types, an ABI header `linux/kho/abi/luo.h`, and `uapi/linux/liveupdate.h`; compiled away to `-EOPNOTSUPP` stubs when `CONFIG_LIVEUPDATE` is off.
- Risks/study notes: the API splits outgoing vs incoming lifecycle state explicitly; `compatible` strings are fixed-size ABI identifiers; file handlers may attach private runtime data that must be symmetrically cleaned in `unpreserve()`.
