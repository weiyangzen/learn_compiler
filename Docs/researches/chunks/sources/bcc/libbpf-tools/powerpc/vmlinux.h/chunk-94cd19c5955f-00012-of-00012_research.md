## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

This chunk is the tail of an auto-generated kernel type header for PowerPC libbpf tools. Its purpose is not to implement behavior, but to mirror kernel-visible ABI/type information so BPF programs can compile against kernel structs, callback signatures, tracepoint prototypes, and kfunc declarations without including in-kernel headers directly.

Important visible symbols:
- Compression/memory structs: `struct xz_dec_bcj`, `struct xz_dec_lzma2`, `struct z_stream_s`, `struct zpool`, `struct zpool_driver`, `struct zs_pool`, `struct zspage`, `struct zswap_entry`, `struct zswap_pool`. These expose layout for BPF-side field access when those kernel types appear in tracing contexts.
- Large typedef families:
  - `btf_bpf_*`: BPF helper/kfunc-style callable signatures and typed helper interfaces.
  - `btf_trace_*`: typed tracepoint callback prototypes for many subsystems (`block`, `ext4`, `nfs`, `rpc`, `xfs`, scheduler, IRQ, memory management, networking).
  - Generic kernel callback typedefs like `task_work_func_t`, `syscall_fn`, `writepage_t`, `rpc_action`, `perf_irq_t`, etc.
- Forward declarations near the end (`struct bpf_iter`, `struct acpi_device`, `struct fscrypt_inode_info`, etc.) keep later prototypes valid without full definitions.
- BPF kfunc export block under `#ifndef BPF_NO_KFUNC_PROTOTYPES`: many `extern ... __weak __ksym` declarations such as `bpf_cpumask_*`, `bpf_dynptr_*`, `bpf_iter_*`, `bpf_task_*`, `bpf_wq_*`, and TCP congestion helpers like `cubictcp_*`, `tcp_reno_*`.
- Closing config/compat guards:
  - `#ifndef BPF_NO_KFUNC_PROTOTYPES`
  - `#ifndef BPF_NO_PRESERVE_ACCESS_INDEX`
  - header guard close `#endif /* __VMLINUX_H__ */`

Dependencies and integration role:
- Depends on earlier macro/type definitions in the same generated header (`__weak`, `__ksym`, `__bpf_fastcall`, integer typedefs, kernel structs, enums).
- Serves as a generated contract between libbpf/BPF source and a specific kernel BTF snapshot for the PowerPC target.
- The `btf_trace_*` typedef coverage is especially relevant for typed tracing/tracepoint attachment and BTF-assisted verification.
- The kfunc prototypes expose verifier-known callable kernel symbols; user BPF code can reference them symbolically, but availability still depends on runtime kernel support.

Risks:
- Strong kernel/version coupling: this file is architecture- and BTF-snapshot-specific, so stale regeneration can cause field/prototype mismatch or rejected BPF loads.
- Kfunc presence is not guaranteed just because a prototype exists here; verifier/runtime support can differ by kernel config/version.
- The header is extremely broad; compile cost and symbol noise are high, and accidental reliance on unstable/internal kernel types is easy.
- Because this is only the tail chunk, some referenced structs/macros/enums are defined earlier; conclusions about full coverage or exact generation settings should stay limited.

Study notes:
- Treat this as generated ABI metadata, not handwritten logic.
- `__weak __ksym` marks BPF-callable kernel symbols in a form consumable by libbpf/Clang.
- `BPF_NO_KFUNC_PROTOTYPES` disables this callable symbol surface if a build wants only struct layouts.
- `BPF_NO_PRESERVE_ACCESS_INDEX` closing pragma indicates the file participates in CO-RE field relocation support earlier in the header.
- For research, the most useful grouping here is: typed tracepoint signatures, generic callback typedefs, and the final kfunc export catalog.
