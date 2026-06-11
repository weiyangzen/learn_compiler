# Research: sources/bpf-next/include/linux/fprobe.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/fprobe.h`
- Purpose: lightweight function probe API built on ftrace, with entry/exit callbacks and optional kprobe sharing.
- Important symbols:
  - Callback typedefs `fprobe_entry_cb`, `fprobe_exit_cb`.
  - Address/hash metadata structs `fprobe_hlist_node` and `fprobe_hlist`.
  - Main `struct fprobe` with miss counter, flags, entry data size, handlers, and address lists.
  - Flags `FPROBE_FL_DISABLED` and `FPROBE_FL_KPROBE_SHARED`.
  - Registration APIs by filter/IP/symbol plus unregister/count helpers under `CONFIG_FPROBE`.
  - Soft toggle helpers `disable_fprobe()`/`enable_fprobe()`.
- Dependencies: ftrace, RCU, refcount/rhashtable/slab infrastructure.
- Integration role: convenience layer over ftrace for dynamic instrumentation with optional per-entry private data.
- Risks: disabled config yields `-EOPNOTSUPP` stubs. `entry_data_size` is limited to `MAX_FPROBE_DATA_SIZE`; callers must respect that contract. “Soft-disabled” still leaves hooks installed.
- Study notes: the dual hash structures suggest separate fast-path lookup and existence tracking; implementation details matter for performance.
