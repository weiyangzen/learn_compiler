# Research: sources/bpf-next/include/linux/percpu-refcount.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/percpu-refcount.h`
- Implements scalable reference counts that use per-CPU increments in the fast path and switch to atomic mode for teardown.
- Important symbols are `struct percpu_ref`, `struct percpu_ref_data`, the low-bit mode/dead flags in `percpu_count_ptr`, init flags (`PERCPU_REF_INIT_*`), and APIs such as `percpu_ref_init()`, `percpu_ref_switch_to_atomic()`, `percpu_ref_switch_to_percpu()`, `percpu_ref_kill()`, `percpu_ref_tryget_live()`, and inline get/put helpers.
- Dependencies are atomics, per-CPU operations, RCU, and allocation flags. The fast-path inline helpers rely on `__ref_is_percpu()` and precise memory-ordering comments.
- Integration role: subsystems with very hot refcount traffic can reduce contention while still providing a shutdown/release callback model.
- Risks and study notes: the teardown contract is stricter than normal `refcount_t`/`atomic_t` semantics: callers must kill before dropping the initial reference. The pointer tagging and RCU ordering are subtle; this header is worth reading with its comments before changing any lifecycle code.
