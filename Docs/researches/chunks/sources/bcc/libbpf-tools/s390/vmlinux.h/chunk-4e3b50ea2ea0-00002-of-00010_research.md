## `sources/bcc/libbpf-tools/s390/vmlinux.h`

Purpose: this chunk is part of a generated `vmlinux.h` for s390, exposing Linux kernel BTF-derived enums, typedefs, and struct layouts to libbpf/BPF-side C code. It is not algorithmic application logic; its value is ABI shape and constant fidelity.

Important symbols/configuration:
- Large enum surface for kernel UAPI and internal constants across networking, block, tracing, memory, filesystems, RDMA, TPM, io_uring, perf, and s390-specific subsystems.
- s390/arch-relevant pieces are especially prominent:
  - `enum perf_event_s390_regs`, `struct pt_regs`, `user_pt_regs`, `s390_regs`, `s390_fp_regs`, `_sigregs`, `_sigregs_ext`
  - qeth/qdio/diag/ipl/zpci enums and DASD/ECKD/FBA structs such as `dasd_diag_*`, `PFX_eckd_data`, `LRE_eckd_data`, `DE_eckd_data`
- BPF integration anchors:
  - `typedef user_pt_regs bpf_user_pt_regs_t`
  - BPF-related enums such as `execmem_type`, `kfunc_ptr_arg_type`, `special_kfunc_type`, `netns_bpf_attach_type`, `xdp_action`
  - packet/context structs like `struct __sk_buff` begin here
- Kernel scalar/type aliases are defined in bulk: `__u*`, `__s*`, `u8/u16/u32/u64`, `pid_t`, `size_t`, `ktime_t`, `dma_addr_t`, `xfs_*`, etc.
- Complex subsystem layout declarations appear for:
  - traffic control: `struct Qdisc`, `Qdisc_ops`, `Qdisc_class_ops`
  - block/scsi: `blk_mq_tag_set`, `Scsi_Host`
  - device core: `struct device`, `dev_pm_info`, `dev_links_info`
  - compression internals: HUF/FSE/LZ4/ZSTD state structs (`ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_matchState_t`, etc.)

Dependencies:
- Depends on kernel BTF/layout generation rather than normal hand-authored headers.
- Many declarations reference forward-declared kernel structs (`buffer_head`, `folio`, `task_struct`, `net_device`, `module`, `pmu`, `cgroup`, etc.), so consumers can compile against shapes without full definitions.
- Compression-related structs imply kernel inclusion of bundled codec internals; this matters for BTF completeness, not because libbpf-tools necessarily use them directly.

Integration role:
- Serves as the architecture-specific contract between BPF programs/libbpf tooling and the running kernel on s390.
- Enables CO-RE-style field/enum access by mirroring kernel type layouts and constants in userspace-visible C.
- The breadth of included subsystems means one generated header can support probes touching networking, block IO, scheduling, tracing, TPM/security, and arch registers without separately importing many kernel headers.

Risks:
- Extremely version-sensitive: enum values and struct layouts must match the kernel that produced the header.
- Internal kernel structs are present alongside UAPI-like constants; relying on unstable internal fields can break across kernel revisions even if compilation succeeds.
- Architecture specificity is high. Types like `pt_regs`, perf register enums, qeth/qdio/DASD layouts, and some bit widths are s390-specific and not portable.
- Generated headers this large are noisy; it is easy to couple a probe to incidental/internal fields instead of stable tracepoint arguments or helper-visible context.

Study notes:
- Read this as an ABI catalog, not business logic.
- For BPF work, focus first on:
  - register/context structs (`pt_regs`, `bpf_user_pt_regs_t`)
  - packet/context types (`__sk_buff`, XDP-related enums)
  - subsystem structs actually touched by the target probe
- Treat huge enum blocks as authoritative numeric mappings for event/action/state decoding.
- When reviewing tool code that includes this file, check whether it uses stable tracepoint data or raw internal structs; that distinction is the main maintainability signal in this chunk.
