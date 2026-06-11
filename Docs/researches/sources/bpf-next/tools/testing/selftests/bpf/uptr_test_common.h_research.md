# Research: sources/bpf-next/tools/testing/selftests/bpf/uptr_test_common.h

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/uptr_test_common.h`
- Purpose: shared type definitions for tests around `__uptr`/`__kptr`-annotated user/kernel pointers in BPF-visible structs.
- Important symbols/config: `MAGIC_VALUE`, `PAGE_SIZE`; under `__BPF__`, dummy forward references suppress unwanted forward-BTF generation; otherwise `__uptr`/`__kptr` are empty host-side markers. Key structs are `user_data`, `nested_udata`, `value_type`, `value_lock_type`, `large_data`, `large_uptr`, `empty_data`, `empty_uptr`, and `kstruct_uptr`.
- Dependencies/integration: relies on BPF-side annotations and visible `struct bpf_spin_lock` / `struct cgroup` types from surrounding compilation context. Tests likely use these layouts for verifier/BTF pointer annotation checks.
- Risks: correctness is entirely layout-driven; even minor field changes alter BTF/verifier expectations. Host-side empty macro definitions mean annotation semantics only exist in BPF compilation mode.
- Study notes: this header is about schema shape, not behavior; read it together with BPF-side tests that consume these structs.
