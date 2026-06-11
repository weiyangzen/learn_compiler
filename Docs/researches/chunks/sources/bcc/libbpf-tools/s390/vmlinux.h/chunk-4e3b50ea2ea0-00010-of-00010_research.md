## `sources/bcc/libbpf-tools/s390/vmlinux.h`

This chunk is the tail of a generated kernel type/prototype header for s390 BPF work. It does not implement behavior; it exposes ABI-facing declarations that let libbpf/BPF programs compile against kernel BTF types, tracepoint signatures, and kfunc entry points.

- Purpose: provide compile-time declarations for kernel trace hooks, callback typedefs, opaque types, and BPF kfunc prototypes. This is the compatibility layer a BPF program includes instead of normal in-kernel headers.
- Important symbols:
  - `btf_trace_*` typedefs dominate the chunk. These are function-pointer signatures for many kernel tracepoints/events across ext4, io_uring, memory reclaim/compaction, scheduler, networking, XDP, s390 CIO, and especially XFS.
  - Generic callback typedefs follow, such as `device_iter_t`, `iterate_dir_item_t`, `writepage_t`, `xfs_btree_query_range_fn`, `sendmsg_func`, etc. These define callable kernel callback shapes without implementations.
  - Opaque/incomplete declarations like `struct bpf_iter;`, `struct acpi_device;`, `struct nvmem_cell;` keep the header self-contained when only pointer-level type knowledge is needed.
  - The `/* BPF kfuncs */` block exports many `extern ... __weak __ksym` prototypes such as `bpf_cgroup_acquire`, `bpf_cpumask_*`, `bpf_dynptr_*`, iterator helpers, object lifetime helpers, task/cgroup helpers, workqueue helpers, and a few TCP congestion helpers.
- Configuration and conditional behavior:
  - `#ifndef BPF_NO_KFUNC_PROTOTYPES` gates emission of kfunc prototypes, so consumers can suppress them if needed.
  - `#ifndef BPF_NO_PRESERVE_ACCESS_INDEX` / `#pragma clang attribute pop` shows this file participates in CO-RE preserve-access-index handling.
  - `__weak __ksym` indicates kfunc linkage is symbol-based and optional at load/runtime depending on kernel support.
- Dependencies visible here:
  - Heavy dependence on kernel structs and typedefs from earlier in the same generated header: `struct inode`, `struct sock`, `struct xfs_inode`, `struct bpf_dynptr`, `struct cgroup`, `struct task_struct`, `struct cpumask`, many filesystem/network/mm types.
  - The XFS section is especially large, suggesting tools built against this header may rely on broad filesystem tracing coverage.
- Integration role:
  - This header is an ABI snapshot for the target kernel/arch combination. BPF programs in `libbpf-tools` compile against it to get exact field/type/function signatures matching the kernel BTF exposed on s390.
  - The trace typedefs and kfunc prototypes are the interface boundary between generated kernel metadata and hand-written BPF C sources.
- Risks:
  - Staleness is the main risk: if the running kernel BTF/kfunc set diverges from this generated header, loaders may fail or CO-RE relocations may behave unexpectedly.
  - Because this is declaration-only ABI surface, small kernel signature changes can break consumers silently at compile/load time.
  - `__weak __ksym` prototypes do not guarantee runtime availability; tools must tolerate missing kfuncs on older or differently configured kernels.
  - The huge subsystem surface, especially XFS and tracepoint signatures, increases maintenance burden and makes regeneration correctness important.
- Study notes:
  - Read `btf_trace_*` names as tracepoint schema, not callable APIs; the parameter list tells you exactly what event payload a BPF trace program can expect.
  - The kfunc block is the most actionable part for BPF feature work: resource ownership helpers usually come in acquire/release pairs, iterator helpers in `*_new`/`*_next`/`*_destroy` triplets, and container helpers in create/add/remove forms.
  - Since the file ends with include-guard closure and pragma pop, this chunk is the terminal section of the generated `vmlinux.h`.
