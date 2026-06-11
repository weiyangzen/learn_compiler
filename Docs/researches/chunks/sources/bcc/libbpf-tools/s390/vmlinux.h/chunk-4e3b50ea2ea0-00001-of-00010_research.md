## `sources/bcc/libbpf-tools/s390/vmlinux.h`

This chunk is an s390-specific `vmlinux.h` header used as a kernel ABI mirror for BPF/libbpf tooling. The top of the file sets up BPF/Clang compilation helpers: `__VMLINUX_H__` include guard, `preserve_access_index` via `#pragma clang attribute push`, and helper attributes/macros `__ksym`, `__weak`, and `__bpf_fastcall`. After that, the file is almost entirely generated constant surface: thousands of `enum` and `typedef enum` definitions that expose kernel/UAPI/internal symbolic values to BPF programs and companion userspace code.

Important visible symbol groups:
- BPF core surface: `bpf_cmd`, `bpf_map_type`, `bpf_prog_type`, `bpf_attach_type`, `bpf_func_id`, `bpf_link_type`, `bpf_reg_type`, `bpf_return_type`, many `BPF_F_*` flag enums, ring buffer constants, verifier-related register/type enums, and CO-RE relocation kinds like `bpf_core_relo_kind`.
- Net/kernel UAPI constants: large netlink/route/devlink/ethtool namespaces such as `RTM_*`, `IFLA_*`, `NDA_*`, `DEVLINK_*`, `ETHTOOL_*`, `XFRM_*`, `TCP_*`, `UDP_*`, `IPPROTO_*`.
- Filesystem/block/tracing/kernel internals: `BTRFS_*`, `EXT4_*`, `FTRACE_*`, `TRACE_EVENT_*`, `BLK_*`, `REQ_F_*`, `QUEUE_FLAG_*`, `SB_*`, quota and scheduler enums.
- s390-specific material: `HWCAP_NR_*`, `INSTR_*`, `LONG_INSN_*`, `S390_CPU_FEATURE_*`, `PSW_BITS_*`, `arch_id`, `cpuhp_state` entries with s390 hooks, and device/channel related enums.
- Compression/crypto parser state copied into typedef enums: `ZSTD_*`, `BIT_DStream_status`, `inflate_mode`, `block_state`, `FSE_repeat`, `HUF_repeat`, `ZSTD_strategy`, etc.

Dependencies and configuration visible in the chunk:
- Requires Clang features for `__has_attribute` and `preserve_access_index`; this strongly suggests CO-RE-style field access preservation.
- No `#include`s appear in this chunk; it is intended to be self-contained as a generated type/constants header.
- The file depends on kernel BTF/kernel headers at generation time, even though that generation step is not shown here.

Integration role:
- Serves as the constant/type vocabulary layer between `libbpf-tools` code and the target s390 kernel ABI.
- Because the path is `bcc/libbpf-tools/s390/vmlinux.h`, this header is architecture-scoped; tools built against it can use kernel enum values without pulling live kernel headers at compile time.
- The mix of UAPI and internal enums suggests consumers may include both userspace control-plane code and BPF-side programs that need exact numeric values.

Risks:
- This looks generated and very drift-prone: if it does not match the target kernel’s BTF/UAPI, BPF CO-RE assumptions or enum values can silently diverge.
- The namespace is extremely broad and polluting. Generic identifiers like `false`, `true`, `Opt_*`, `REGISTER`, `INDEX`, `DONE`, `UNUSED`, etc. can collide with project code or system headers.
- Being architecture-specific, values and available enums may differ from non-s390 `vmlinux.h` variants.
- This chunk is only a partial view; many likely-important structs are not visible here, so using it for field-layout research alone would be incomplete.

Study notes:
- Treat this as generated ABI data, not hand-maintained logic.
- For research, navigate by subsystem prefix (`BPF_`, `IFLA_`, `DEVLINK_`, `BTRFS_`, `EXT4_`, `TRACE_`, `S390_`) rather than reading linearly.
- The first few macros are the most semantically important part of the header design; the rest is primarily numeric compatibility surface.
